# Cloud Deploy Multi-Service Experiment

A scientific experiment to test whether Google Cloud Deploy re-deploys **all services** in a multi-service release, or only services whose container images have changed.

## 🎯 The Question

When using Cloud Deploy with multiple services in a single pipeline:
- Does it redeploy **all services** on every release, even if only one service changed?
- Or does it intelligently redeploy **only the services** whose images changed?

**This matters** because the answer determines:
- Whether you need separate pipelines per service
- Deployment time for large microservice architectures
- Risk of unnecessary service disruptions

## 📁 Repository Contents

- **[experiment.md](./experiment.md)** - Full experiment design, hypothesis, and test procedures
- **[spec.md](./spec.md)** - Complete GCP setup guide with all commands needed for a fresh project
- **[claude.md](./claude.md)** - Context for AI assistants to help you run and interpret the experiment

## 🚀 Quick Start

### Prerequisites
- Google Cloud SDK (`gcloud`) installed
- Docker installed and running
- A GCP project with billing enabled

### Run the Experiment

1. **Set up your GCP environment** (follow [spec.md](./spec.md))
   ```bash
   export PROJECT_ID="your-project-id"
   export ARTIFACT_PROJECT_ID="your-project-id"
   export REGION="us-central1"
   export REPOSITORY="experiment-repo"
   ```

2. **Enable APIs and create resources**
   ```bash
   # Enable required APIs
   gcloud services enable clouddeploy.googleapis.com run.googleapis.com artifactregistry.googleapis.com

   # Create Artifact Registry
   gcloud artifacts repositories create $REPOSITORY \
     --repository-format=docker \
     --location=$REGION
   ```

3. **Run the experiment** (takes ~5 minutes)
   ```bash
   ./experiment.sh
   ```

4. **Analyze results**
   ```bash
   # Results will show whether unchanged services were redeployed
   ```

## 📊 Expected Results

### Scenario A: Cloud Deploy Re-deploys Everything
```
Test 2: Only service-a changed
❌ Service-B WAS redeployed (revisions: 1 -> 2)

Test 3: Only service-b changed
❌ Service-A WAS redeployed (revisions: 2 -> 3)

CONCLUSION: Use separate pipelines per service
```

### Scenario B: Cloud Deploy is Smart
```
Test 2: Only service-a changed
✅ Service-B was NOT redeployed (revisions: 1)

Test 3: Only service-b changed
✅ Service-A was NOT redeployed (revisions: 2)

CONCLUSION: One pipeline for all services is fine!
```

## 🧪 How It Works

1. **Test 1**: Deploy two services (A and B) with v1.0.0
2. **Test 2**: Update only service A to v1.0.1, measure if B gets redeployed
3. **Test 3**: Update only service B to v1.0.1, measure if A gets redeployed

**Measurement**: Cloud Run revision counts before and after each deployment

## 💰 Cost

This experiment costs less than **$1 USD**:
- Cloud Run: ~$0.10
- Cloud Deploy: Free (under 5 targets)
- Artifact Registry: ~$0.10

**Don't forget to run cleanup commands after!**

## 🧹 Cleanup

```bash
# Delete all resources
gcloud run services delete service-a --region=$REGION --quiet
gcloud run services delete service-b --region=$REGION --quiet
gcloud deploy delivery-pipelines delete experiment-pipeline --region=$REGION --force --quiet
gcloud artifacts repositories delete $REPOSITORY --location=$REGION --quiet
```

## 📚 Documentation

- [experiment.md](./experiment.md) - Complete experiment design with all test scenarios
- [spec.md](./spec.md) - Step-by-step GCP setup instructions
- [claude.md](./claude.md) - AI assistant guidance for helping users

## 🤝 Contributing

Found an issue or have suggestions? Open an issue or pull request!

## ⚖️ License

MIT License - feel free to use this experiment in your own organization.

## 🙋 FAQ

**Q: Can I run this in production?**
A: No, use a dedicated dev/test project.

**Q: How long does it take?**
A: Approximately 5-8 minutes.

**Q: What if results are inconsistent?**
A: That would be surprising and worth investigating further.

**Q: Does this work with GKE?**
A: The same concept applies, but you'd need to modify manifests for GKE targets.

---

**Note**: This experiment addresses a common question that Google Cloud documentation doesn't explicitly answer. Running controlled experiments like this is a great way to understand platform behavior when documentation is unclear.
