# Cloud Deploy Multi-Service Experiment

## Hypothesis

**H0 (Null)**: Cloud Deploy will re-deploy ALL services in a release, even if their images haven't changed.

**H1 (Alternative)**: Cloud Deploy will only deploy services whose images have changed.

## What We'll Measure

1. Cloud Run revision timestamps - Did a new revision get created?
2. Cloud Run revision traffic - Did traffic shift to a new revision?
3. Cloud Deploy rollout logs - What did Cloud Deploy actually do?
4. Pod/container restart times (if using GKE) - Did containers restart?

---

## Experiment Setup

### Step 1: Create Two Simple Services

```bash
# Create experiment directory
mkdir ~/cloud-deploy-experiment
cd ~/cloud-deploy-experiment
```

**Service A (service-a.yaml):**
```yaml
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
      - image: service-a-image  # Placeholder
        ports:
        - containerPort: 8080
        env:
        - name: SERVICE_NAME
          value: "service-a"
```

**Service B (service-b.yaml):**
```yaml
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
      - image: service-b-image  # Placeholder
        ports:
        - containerPort: 8080
        env:
        - name: SERVICE_NAME
          value: "service-b"
```

**Skaffold config (skaffold.yaml):**
```yaml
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
```

**Cloud Deploy pipeline (clouddeploy.yaml):**
```yaml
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
  location: projects/PROJECT_ID/locations/REGION
```

### Step 2: Deploy Pipeline

```bash
# Register pipeline
gcloud deploy apply --file=clouddeploy.yaml \
  --region=REGION \
  --project=PROJECT_ID
```

### Step 3: Build Initial Images

```bash
# Build service-a v1.0.0
echo 'FROM nginx:alpine
RUN echo "Service A - Version 1.0.0" > /usr/share/nginx/html/index.html' > Dockerfile-a

docker build -f Dockerfile-a -t REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-a:1.0.0 .
docker push REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-a:1.0.0

# Build service-b v1.0.0
echo 'FROM nginx:alpine
RUN echo "Service B - Version 1.0.0" > /usr/share/nginx/html/index.html' > Dockerfile-b

docker build -f Dockerfile-b -t REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-b:1.0.0 .
docker push REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-b:1.0.0
```

---

## Experiment Execution

### Test 1: Baseline - Deploy Both Services

```bash
# Record current state BEFORE deployment
echo "=== BEFORE Deployment 1 ===" > experiment-log.txt
date >> experiment-log.txt

gcloud run revisions list \
  --service=service-a \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,creationTimestamp,status)" >> experiment-log.txt 2>&1

gcloud run revisions list \
  --service=service-b \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,creationTimestamp,status)" >> experiment-log.txt 2>&1

# Deploy release 1
gcloud deploy releases create release-001 \
  --delivery-pipeline=experiment-pipeline \
  --region=REGION \
  --project=PROJECT_ID \
  --images="service-a-image=REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-a:1.0.0,service-b-image=REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-b:1.0.0"

# Wait for deployment to complete
sleep 60

# Record state AFTER deployment
echo -e "\n=== AFTER Deployment 1 ===" >> experiment-log.txt
date >> experiment-log.txt

gcloud run revisions list \
  --service=service-a \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,creationTimestamp,status)" >> experiment-log.txt

gcloud run revisions list \
  --service=service-b \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,creationTimestamp,status)" >> experiment-log.txt
```

### Test 2: Critical Test - Update Only Service A

```bash
# Build service-a v1.0.1 (changed)
echo 'FROM nginx:alpine
RUN echo "Service A - Version 1.0.1 - UPDATED!" > /usr/share/nginx/html/index.html' > Dockerfile-a

docker build -f Dockerfile-a -t REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-a:1.0.1 .
docker push REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-a:1.0.1

# DO NOT rebuild service-b, keep it at 1.0.0

# Record state BEFORE deployment 2
echo -e "\n=== BEFORE Deployment 2 (Only service-a changed) ===" >> experiment-log.txt
date >> experiment-log.txt

# Save current revision count
SERVICE_B_REVISIONS_BEFORE=$(gcloud run revisions list \
  --service=service-b \
  --region=REGION \
  --project=PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service B revision count before: $SERVICE_B_REVISIONS_BEFORE" >> experiment-log.txt

# Deploy release 2 - ONLY service-a image changed
gcloud deploy releases create release-002 \
  --delivery-pipeline=experiment-pipeline \
  --region=REGION \
  --project=PROJECT_ID \
  --images="service-a-image=REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-a:1.0.1,service-b-image=REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-b:1.0.0"

# Wait for deployment
sleep 60

# Record state AFTER deployment 2
echo -e "\n=== AFTER Deployment 2 ===" >> experiment-log.txt
date >> experiment-log.txt

# Check if service-b got a new revision
SERVICE_B_REVISIONS_AFTER=$(gcloud run revisions list \
  --service=service-b \
  --region=REGION \
  --project=PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service B revision count after: $SERVICE_B_REVISIONS_AFTER" >> experiment-log.txt

# Get detailed revision info
echo -e "\nService A revisions:" >> experiment-log.txt
gcloud run revisions list \
  --service=service-a \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,image,creationTimestamp,status)" >> experiment-log.txt

echo -e "\nService B revisions:" >> experiment-log.txt
gcloud run revisions list \
  --service=service-b \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,image,creationTimestamp,status)" >> experiment-log.txt
```

### Test 3: Control - Update Only Service B

```bash
# Build service-b v1.0.1 (now change B, not A)
echo 'FROM nginx:alpine
RUN echo "Service B - Version 1.0.1 - UPDATED!" > /usr/share/nginx/html/index.html' > Dockerfile-b

docker build -f Dockerfile-b -t REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-b:1.0.1 .
docker push REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-b:1.0.1

# Record state before
echo -e "\n=== BEFORE Deployment 3 (Only service-b changed) ===" >> experiment-log.txt
date >> experiment-log.txt

SERVICE_A_REVISIONS_BEFORE=$(gcloud run revisions list \
  --service=service-a \
  --region=REGION \
  --project=PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service A revision count before: $SERVICE_A_REVISIONS_BEFORE" >> experiment-log.txt

# Deploy release 3 - ONLY service-b changed
gcloud deploy releases create release-003 \
  --delivery-pipeline=experiment-pipeline \
  --region=REGION \
  --project=PROJECT_ID \
  --images="service-a-image=REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-a:1.0.1,service-b-image=REGION-docker.pkg.dev/ARTIFACT_PROJECT_ID/REPOSITORY/service-b:1.0.1"

sleep 60

# Check results
echo -e "\n=== AFTER Deployment 3 ===" >> experiment-log.txt
date >> experiment-log.txt

SERVICE_A_REVISIONS_AFTER=$(gcloud run revisions list \
  --service=service-a \
  --region=REGION \
  --project=PROJECT_ID \
  --format="value(name)" | wc -l)

echo "Service A revision count after: $SERVICE_A_REVISIONS_AFTER" >> experiment-log.txt

# Full state
gcloud run revisions list \
  --service=service-a \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,image,creationTimestamp)" >> experiment-log.txt

gcloud run revisions list \
  --service=service-b \
  --region=REGION \
  --project=PROJECT_ID \
  --format="table(name,image,creationTimestamp)" >> experiment-log.txt
```

---

## Analysis Script

**analyze-results.sh:**
```bash
#!/bin/bash

echo "========================================"
echo "Cloud Deploy Multi-Service Experiment"
echo "========================================"
echo ""

# Test 2 Analysis: Did service-b redeploy when unchanged?
echo "TEST 2: Only service-a changed (1.0.0 -> 1.0.1)"
echo "Question: Did service-b get redeployed?"
echo ""

SERVICE_B_BEFORE=$(grep "Service B revision count before:" experiment-log.txt | tail -1 | awk '{print $NF}')
SERVICE_B_AFTER=$(grep "Service B revision count after:" experiment-log.txt | head -1 | awk '{print $NF}')

if [ "$SERVICE_B_AFTER" -gt "$SERVICE_B_BEFORE" ]; then
    echo "❌ HYPOTHESIS CONFIRMED: Service-B WAS redeployed"
    echo "   Revisions before: $SERVICE_B_BEFORE"
    echo "   Revisions after: $SERVICE_B_AFTER"
    echo "   Cloud Deploy re-deploys ALL services, even unchanged ones"
else
    echo "✅ HYPOTHESIS REJECTED: Service-B was NOT redeployed"
    echo "   Revisions: $SERVICE_B_BEFORE (unchanged)"
    echo "   Cloud Deploy is smart - only deploys changed services!"
fi

echo ""
echo "----------------------------------------"
echo ""

# Test 3 Analysis: Did service-a redeploy when unchanged?
echo "TEST 3: Only service-b changed (1.0.0 -> 1.0.1)"
echo "Question: Did service-a get redeployed?"
echo ""

# Get last occurrence from each test
SERVICE_A_BEFORE=$(grep "Service A revision count before:" experiment-log.txt | tail -1 | awk '{print $NF}')
SERVICE_A_AFTER=$(grep "Service A revision count after:" experiment-log.txt | tail -1 | awk '{print $NF}')

if [ "$SERVICE_A_AFTER" -gt "$SERVICE_A_BEFORE" ]; then
    echo "❌ CONFIRMED: Service-A WAS redeployed"
    echo "   Revisions before: $SERVICE_A_BEFORE"
    echo "   Revisions after: $SERVICE_A_AFTER"
else
    echo "✅ CONFIRMED: Service-A was NOT redeployed"
    echo "   Revisions: $SERVICE_A_BEFORE (unchanged)"
fi

echo ""
echo "========================================"
echo "CONCLUSION:"
echo "========================================"

if [ "$SERVICE_B_AFTER" -gt "$SERVICE_B_BEFORE" ] && [ "$SERVICE_A_AFTER" -gt "$SERVICE_A_BEFORE" ]; then
    echo "Cloud Deploy DOES re-deploy all services in a release,"
    echo "even when their images haven't changed."
    echo ""
    echo "RECOMMENDATION: Use separate pipelines per service"
else
    echo "Cloud Deploy is SMART - it only deploys services"
    echo "whose images have actually changed."
    echo ""
    echo "RECOMMENDATION: One pipeline for all services is fine!"
fi

echo ""
```

---

## Expected Outcomes

### Scenario A: Cloud Deploy Re-deploys Everything
```
TEST 2: Only service-a changed
❌ Service-B WAS redeployed
   Revisions before: 1
   Revisions after: 2

TEST 3: Only service-b changed
❌ Service-A WAS redeployed
   Revisions before: 2
   Revisions after: 3

CONCLUSION: Use separate pipelines!
```

### Scenario B: Cloud Deploy is Smart
```
TEST 2: Only service-a changed
✅ Service-B was NOT redeployed
   Revisions: 1 (unchanged)

TEST 3: Only service-b changed
✅ Service-A was NOT redeployed
   Revisions: 2 (unchanged)

CONCLUSION: One pipeline is fine!
```

---

## Additional Validation

Check Cloud Deploy rollout details:
```bash
# Get rollout details to see what actually happened
gcloud deploy rollouts describe \
  $(gcloud deploy rollouts list \
    --delivery-pipeline=experiment-pipeline \
    --release=release-002 \
    --region=REGION \
    --project=PROJECT_ID \
    --format="value(name)" | head -1) \
  --delivery-pipeline=experiment-pipeline \
  --release=release-002 \
  --region=REGION \
  --project=PROJECT_ID

# Look for logs like:
# "Applied service: service-a" ✓
# "Applied service: service-b" ✓ or ✗
```

---

## Cleanup

```bash
# Delete everything
gcloud run services delete service-a \
  --region=REGION \
  --project=PROJECT_ID \
  --quiet

gcloud run services delete service-b \
  --region=REGION \
  --project=PROJECT_ID \
  --quiet

gcloud deploy delete --file=clouddeploy.yaml \
  --region=REGION \
  --project=PROJECT_ID \
  --force
```

---

## Run the Full Experiment

```bash
# Make scripts executable
chmod +x analyze-results.sh

# Run all tests (takes ~5 minutes)
bash -x experiment.sh

# Analyze results
./analyze-results.sh

# View full log
cat experiment-log.txt
```
