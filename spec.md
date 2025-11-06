# GCP Setup Specification

This document provides all the commands needed to set up a fresh GCP project to run the Cloud Deploy multi-service experiment.

## Prerequisites

- Google Cloud SDK (`gcloud`) installed and authenticated
- Docker installed and running
- A GCP organization or billing account

---

## Environment Variables

Set these variables to customize your setup:

```bash
export PROJECT_ID="your-project-id"              # Your GCP project ID for Cloud Run
export ARTIFACT_PROJECT_ID="your-project-id"     # Project ID for Artifact Registry (can be same as PROJECT_ID)
export REGION="us-central1"                       # GCP region
export REPOSITORY="experiment-repo"               # Artifact Registry repository name
```

---

## Step 1: Create GCP Project (Optional)

If you need to create a new project:

```bash
# Create a new project
gcloud projects create $PROJECT_ID --name="Cloud Deploy Experiment"

# Set the project as default
gcloud config set project $PROJECT_ID

# Link billing account (replace BILLING_ACCOUNT_ID with your billing account)
# List billing accounts: gcloud billing accounts list
gcloud billing projects link $PROJECT_ID --billing-account=BILLING_ACCOUNT_ID
```

---

## Step 2: Enable Required APIs

```bash
# Set project
gcloud config set project $PROJECT_ID

# Enable all required APIs
gcloud services enable \
  clouddeploy.googleapis.com \
  run.googleapis.com \
  artifactregistry.googleapis.com \
  cloudbuild.googleapis.com \
  storage.googleapis.com \
  compute.googleapis.com

# Wait for APIs to be fully enabled (takes 1-2 minutes)
echo "Waiting for APIs to be enabled..."
sleep 120
```

---

## Step 3: Create Artifact Registry Repository

```bash
# Create Artifact Registry repository for Docker images
gcloud artifacts repositories create $REPOSITORY \
  --repository-format=docker \
  --location=$REGION \
  --description="Repository for Cloud Deploy experiment" \
  --project=$ARTIFACT_PROJECT_ID

# Configure Docker authentication for Artifact Registry
gcloud auth configure-docker ${REGION}-docker.pkg.dev
```

---

## Step 4: Set Up IAM Permissions

```bash
# Get the Cloud Deploy service account
CLOUD_DEPLOY_SA=$(gcloud projects describe $PROJECT_ID \
  --format="value(projectNumber)")@clouddeploy-deployer.iam.gserviceaccount.com

echo "Cloud Deploy Service Account: $CLOUD_DEPLOY_SA"

# Grant Cloud Deploy permissions to deploy to Cloud Run
gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$CLOUD_DEPLOY_SA" \
  --role="roles/run.admin"

gcloud projects add-iam-policy-binding $PROJECT_ID \
  --member="serviceAccount:$CLOUD_DEPLOY_SA" \
  --role="roles/iam.serviceAccountUser"

# Grant Cloud Deploy permissions to read from Artifact Registry
gcloud artifacts repositories add-iam-policy-binding $REPOSITORY \
  --location=$REGION \
  --member="serviceAccount:$CLOUD_DEPLOY_SA" \
  --role="roles/artifactregistry.reader" \
  --project=$ARTIFACT_PROJECT_ID
```

---

## Step 5: Create Service Configuration Files

```bash
# Create experiment directory
mkdir -p ~/cloud-deploy-experiment
cd ~/cloud-deploy-experiment

# Create service-a.yaml
cat > service-a.yaml <<EOF
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: service-a
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/minScale: "1"
    spec:
      containers:
      - image: service-a-image
        ports:
        - containerPort: 8080
        env:
        - name: SERVICE_NAME
          value: "service-a"
EOF

# Create service-b.yaml
cat > service-b.yaml <<EOF
apiVersion: serving.knative.dev/v1
kind: Service
metadata:
  name: service-b
spec:
  template:
    metadata:
      annotations:
        autoscaling.knative.dev/minScale: "1"
    spec:
      containers:
      - image: service-b-image
        ports:
        - containerPort: 8080
        env:
        - name: SERVICE_NAME
          value: "service-b"
EOF

# Create skaffold.yaml
cat > skaffold.yaml <<EOF
apiVersion: skaffold/v4beta1
kind: Config
metadata:
  name: multi-service-test
manifests:
  rawYaml:
  - service-a.yaml
  - service-b.yaml
deploy:
  cloudrun: {}
EOF

# Create clouddeploy.yaml
cat > clouddeploy.yaml <<EOF
apiVersion: deploy.cloud.google.com/v1
kind: DeliveryPipeline
metadata:
  name: experiment-pipeline
serialPipeline:
  stages:
  - targetId: dev
---
apiVersion: deploy.cloud.google.com/v1
kind: Target
metadata:
  name: dev
run:
  location: projects/$PROJECT_ID/locations/$REGION
EOF
```

---

## Step 6: Register Cloud Deploy Pipeline

```bash
# Register the pipeline
gcloud deploy apply --file=clouddeploy.yaml \
  --region=$REGION \
  --project=$PROJECT_ID

# Verify pipeline was created
gcloud deploy delivery-pipelines describe experiment-pipeline \
  --region=$REGION \
  --project=$PROJECT_ID
```

---

## Step 7: Build and Push Initial Images

```bash
# Build and push service-a v1.0.0
cat > Dockerfile-a <<EOF
FROM nginx:alpine
RUN echo "Service A - Version 1.0.0" > /usr/share/nginx/html/index.html
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
EOF

docker build -f Dockerfile-a -t ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-a:1.0.0 .
docker push ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-a:1.0.0

# Build and push service-b v1.0.0
cat > Dockerfile-b <<EOF
FROM nginx:alpine
RUN echo "Service B - Version 1.0.0" > /usr/share/nginx/html/index.html
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
EOF

docker build -f Dockerfile-b -t ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-b:1.0.0 .
docker push ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-b:1.0.0
```

---

## Step 8: Create Experiment Scripts

**Create experiment.sh:**
```bash
cat > experiment.sh <<'SCRIPT_EOF'
#!/bin/bash

# Source environment variables
source ./env.sh

echo "Starting Cloud Deploy Experiment..."
echo "Project: $PROJECT_ID"
echo "Region: $REGION"
echo ""

# Test 1: Deploy both services initially
echo "=== Test 1: Deploying both services (baseline) ==="
gcloud deploy releases create release-001 \
  --delivery-pipeline=experiment-pipeline \
  --region=$REGION \
  --project=$PROJECT_ID \
  --images="service-a-image=${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-a:1.0.0,service-b-image=${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-b:1.0.0"

echo "Waiting for deployment to complete..."
sleep 90

# Test 2: Build new service-a, keep service-b unchanged
echo -e "\n=== Test 2: Building service-a v1.0.1 ==="
cat > Dockerfile-a <<EOF
FROM nginx:alpine
RUN echo "Service A - Version 1.0.1 - UPDATED!" > /usr/share/nginx/html/index.html
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
EOF

docker build -f Dockerfile-a -t ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-a:1.0.1 .
docker push ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-a:1.0.1

# Record service-b revision count before
SERVICE_B_BEFORE=$(gcloud run revisions list \
  --service=service-b \
  --region=$REGION \
  --project=$PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service B revisions before: $SERVICE_B_BEFORE"

# Deploy with only service-a changed
gcloud deploy releases create release-002 \
  --delivery-pipeline=experiment-pipeline \
  --region=$REGION \
  --project=$PROJECT_ID \
  --images="service-a-image=${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-a:1.0.1,service-b-image=${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-b:1.0.0"

sleep 90

# Check service-b revision count after
SERVICE_B_AFTER=$(gcloud run revisions list \
  --service=service-b \
  --region=$REGION \
  --project=$PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service B revisions after: $SERVICE_B_AFTER"

# Test 3: Build new service-b, keep service-a unchanged
echo -e "\n=== Test 3: Building service-b v1.0.1 ==="
cat > Dockerfile-b <<EOF
FROM nginx:alpine
RUN echo "Service B - Version 1.0.1 - UPDATED!" > /usr/share/nginx/html/index.html
EXPOSE 8080
CMD ["nginx", "-g", "daemon off;"]
EOF

docker build -f Dockerfile-b -t ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-b:1.0.1 .
docker push ${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-b:1.0.1

# Record service-a revision count before
SERVICE_A_BEFORE=$(gcloud run revisions list \
  --service=service-a \
  --region=$REGION \
  --project=$PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service A revisions before: $SERVICE_A_BEFORE"

# Deploy with only service-b changed
gcloud deploy releases create release-003 \
  --delivery-pipeline=experiment-pipeline \
  --region=$REGION \
  --project=$PROJECT_ID \
  --images="service-a-image=${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-a:1.0.1,service-b-image=${REGION}-docker.pkg.dev/${ARTIFACT_PROJECT_ID}/${REPOSITORY}/service-b:1.0.1"

sleep 90

# Check service-a revision count after
SERVICE_A_AFTER=$(gcloud run revisions list \
  --service=service-a \
  --region=$REGION \
  --project=$PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service A revisions after: $SERVICE_A_AFTER"

# Generate results
echo ""
echo "========================================"
echo "EXPERIMENT RESULTS"
echo "========================================"
echo ""
echo "Test 2: Only service-a changed"
if [ "$SERVICE_B_AFTER" -gt "$SERVICE_B_BEFORE" ]; then
    echo "❌ Service-B WAS redeployed (revisions: $SERVICE_B_BEFORE -> $SERVICE_B_AFTER)"
else
    echo "✅ Service-B was NOT redeployed (revisions: $SERVICE_B_BEFORE)"
fi

echo ""
echo "Test 3: Only service-b changed"
if [ "$SERVICE_A_AFTER" -gt "$SERVICE_A_BEFORE" ]; then
    echo "❌ Service-A WAS redeployed (revisions: $SERVICE_A_BEFORE -> $SERVICE_A_AFTER)"
else
    echo "✅ Service-A was NOT redeployed (revisions: $SERVICE_A_BEFORE)"
fi

echo ""
echo "========================================"
SCRIPT_EOF

chmod +x experiment.sh
```

**Create env.sh:**
```bash
cat > env.sh <<EOF
#!/bin/bash
export PROJECT_ID="$PROJECT_ID"
export ARTIFACT_PROJECT_ID="$ARTIFACT_PROJECT_ID"
export REGION="$REGION"
export REPOSITORY="$REPOSITORY"
EOF

chmod +x env.sh
```

---

## Step 9: Run the Experiment

```bash
# Run the experiment
./experiment.sh
```

---

## Verification Commands

```bash
# List all Cloud Run services
gcloud run services list --region=$REGION --project=$PROJECT_ID

# List all revisions for service-a
gcloud run revisions list \
  --service=service-a \
  --region=$REGION \
  --project=$PROJECT_ID \
  --format="table(name,image,creationTimestamp,status)"

# List all revisions for service-b
gcloud run revisions list \
  --service=service-b \
  --region=$REGION \
  --project=$PROJECT_ID \
  --format="table(name,image,creationTimestamp,status)"

# View Cloud Deploy releases
gcloud deploy releases list \
  --delivery-pipeline=experiment-pipeline \
  --region=$REGION \
  --project=$PROJECT_ID

# View detailed rollout information
gcloud deploy rollouts list \
  --delivery-pipeline=experiment-pipeline \
  --release=release-002 \
  --region=$REGION \
  --project=$PROJECT_ID
```

---

## Cleanup

```bash
# Delete Cloud Run services
gcloud run services delete service-a \
  --region=$REGION \
  --project=$PROJECT_ID \
  --quiet

gcloud run services delete service-b \
  --region=$REGION \
  --project=$PROJECT_ID \
  --quiet

# Delete Cloud Deploy pipeline
gcloud deploy delivery-pipelines delete experiment-pipeline \
  --region=$REGION \
  --project=$PROJECT_ID \
  --force \
  --quiet

# Delete Artifact Registry repository
gcloud artifacts repositories delete $REPOSITORY \
  --location=$REGION \
  --project=$ARTIFACT_PROJECT_ID \
  --quiet

# Optional: Delete the project entirely
# gcloud projects delete $PROJECT_ID --quiet
```

---

## Troubleshooting

### Permission Denied Errors

```bash
# Re-check IAM permissions
gcloud projects get-iam-policy $PROJECT_ID \
  --flatten="bindings[].members" \
  --filter="bindings.members:*clouddeploy*"
```

### Docker Push Fails

```bash
# Re-authenticate Docker
gcloud auth configure-docker ${REGION}-docker.pkg.dev

# Or use application default credentials
gcloud auth application-default login
```

### Cloud Deploy Rollout Fails

```bash
# View detailed rollout logs
gcloud deploy rollouts describe ROLLOUT_NAME \
  --delivery-pipeline=experiment-pipeline \
  --release=RELEASE_NAME \
  --region=$REGION \
  --project=$PROJECT_ID
```

### API Not Enabled

```bash
# Check if all APIs are enabled
gcloud services list --enabled --project=$PROJECT_ID | grep -E "(deploy|run|artifacts)"
```

---

## Cost Estimation

This experiment should cost less than $1 USD:
- Cloud Run: ~$0.10 (minimal traffic, short duration)
- Cloud Deploy: Free (under 5 targets)
- Artifact Registry: ~$0.10 (storage for images)
- Cloud Build: Free tier covers this experiment

**Note**: Make sure to run the cleanup commands after the experiment to avoid ongoing charges.
