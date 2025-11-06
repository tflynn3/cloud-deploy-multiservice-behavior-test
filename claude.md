# Claude AI Assistant Context

This document provides context for AI assistants (like Claude) to help users run and understand this Cloud Deploy experiment.

---

## Project Overview

### Purpose
This repository contains a scientific experiment to definitively answer the question:

**Does Google Cloud Deploy re-deploy ALL services in a multi-service release, or only services whose container images have changed?**

This is a critical question for organizations using Cloud Deploy with multiple microservices, as it affects:
- Deployment time
- Resource consumption
- Risk of unnecessary service disruptions
- Pipeline architecture decisions (one pipeline vs. multiple pipelines)

### Experiment Design
The experiment uses a controlled scientific approach:

1. **Baseline (Test 1)**: Deploy two services (service-a and service-b) with v1.0.0 images
2. **Critical Test (Test 2)**: Update only service-a to v1.0.1, keep service-b at v1.0.0
   - **Key Question**: Does service-b get redeployed despite no image change?
3. **Control (Test 3)**: Update only service-b to v1.0.1, keep service-a at v1.0.1
   - **Key Question**: Does service-a get redeployed despite no image change?

### Measurement
The experiment tracks:
- Cloud Run revision counts before and after each deployment
- Cloud Run revision timestamps
- Container image tags in revisions
- Cloud Deploy rollout logs

---

## How to Help Users

### Common User Goals

1. **Setting up the experiment**
   - Guide them through `spec.md` step-by-step
   - Help them set environment variables correctly
   - Troubleshoot API enablement and IAM permission issues

2. **Running the experiment**
   - Help execute the experiment script
   - Monitor progress
   - Interpret real-time results

3. **Analyzing results**
   - Help interpret revision counts
   - Explain what the results mean for their architecture
   - Provide recommendations based on findings

4. **Customizing the experiment**
   - Adapt to different GCP regions
   - Use existing projects/resources
   - Add additional services or test cases

---

## Key Concepts to Explain

### Cloud Deploy
- Google Cloud's continuous delivery service
- Manages release progression through deployment targets
- Integrates with Cloud Run, GKE, and other platforms

### Cloud Run Revisions
- Immutable deployments of a Cloud Run service
- New revision = new deployment (even if identical)
- Each revision has a unique name and timestamp
- Tracking revision count shows whether a service was redeployed

### The Core Question
When a Cloud Deploy release includes multiple services:
- **Scenario A**: All service manifests are reapplied, creating new revisions for all services
  - **Implication**: Need separate pipelines per service to avoid unnecessary redeployments
- **Scenario B**: Only services with changed images get redeployed
  - **Implication**: Can safely use one pipeline for all services

---

## Common User Issues & Solutions

### Issue: "I don't have a GCP project"
**Solution**: Walk through Step 1 of `spec.md` to create a new project

### Issue: "Permission denied" errors
**Solution**:
- Verify user has `roles/owner` or `roles/editor` on the project
- Check that Cloud Deploy service account has correct permissions (Step 4 in `spec.md`)
- Ensure APIs are fully enabled (wait 2-3 minutes after enabling)

### Issue: "Docker push fails"
**Solution**:
```bash
gcloud auth configure-docker ${REGION}-docker.pkg.dev
```

### Issue: "I want to use my existing Artifact Registry"
**Solution**: Set `ARTIFACT_PROJECT_ID` and `REPOSITORY` to point to existing resources

### Issue: "Experiment results are ambiguous"
**Solution**: Run verification commands from `spec.md` to see detailed revision history

---

## Interpreting Results

### Result Pattern 1: No New Revisions for Unchanged Services
```
Test 2: Only service-a changed
✅ Service-B was NOT redeployed (revisions: 1)

Test 3: Only service-b changed
✅ Service-A was NOT redeployed (revisions: 2)
```

**Interpretation**: Cloud Deploy is smart! It only deploys services with changed images.

**Recommendation**:
- ✅ Use a single Cloud Deploy pipeline for all related services
- ✅ Faster deployments (only changed services deploy)
- ✅ Lower risk (unchanged services remain untouched)

### Result Pattern 2: New Revisions for All Services
```
Test 2: Only service-a changed
❌ Service-B WAS redeployed (revisions: 1 -> 2)

Test 3: Only service-b changed
❌ Service-A WAS redeployed (revisions: 2 -> 3)
```

**Interpretation**: Cloud Deploy re-applies all service manifests, regardless of image changes.

**Recommendation**:
- ⚠️ Consider separate Cloud Deploy pipelines per service
- ⚠️ Or accept that all services will redeploy together
- ⚠️ Be aware of increased deployment time and risk

---

## Advanced Topics

### Why This Matters

**For small apps (2-3 services)**: Not critical, deployment time difference is negligible

**For microservices (10+ services)**: Critical difference:
- **Pattern 1 (smart)**: 1 service change = 1 service deployment (~30 seconds)
- **Pattern 2 (re-deploy all)**: 1 service change = ALL services redeploy (~5 minutes)

### Alternatives to Test

If results show Pattern 2 (re-deploy all), users might want to test:
1. Using Skaffold profiles to deploy services selectively
2. Using separate Cloud Deploy pipelines per service
3. Using Cloud Build directly instead of Cloud Deploy
4. Using Kubernetes native tools (kubectl, Helm) instead

### Extension Ideas

Users might want to extend the experiment:
- Add a third service to see if pattern holds
- Test with GKE instead of Cloud Run
- Test with different Cloud Deploy strategies (canary, blue/green)
- Measure actual deployment time, not just revision counts
- Test with services that have dependencies

---

## Helping with Cleanup

Always remind users to run cleanup commands to avoid charges:

```bash
# Quick cleanup
gcloud run services delete service-a --region=$REGION --project=$PROJECT_ID --quiet
gcloud run services delete service-b --region=$REGION --project=$PROJECT_ID --quiet
gcloud deploy delivery-pipelines delete experiment-pipeline --region=$REGION --project=$PROJECT_ID --force --quiet
```

If they used a dedicated project for the experiment:
```bash
# Nuclear option: delete entire project
gcloud projects delete $PROJECT_ID --quiet
```

---

## Common Questions

**Q: Can I run this in production?**
A: No, this is an experimental setup. Use a dedicated dev/test project.

**Q: Will this work with GKE?**
A: The same concept applies, but you'd need to modify the manifests to use GKE targets instead of Cloud Run.

**Q: How long does the experiment take?**
A: Approximately 5-8 minutes total (3 deployments × ~90 seconds each, plus Docker build time).

**Q: What if I get different results on different runs?**
A: That would be surprising and worth investigating. The behavior should be deterministic.

**Q: Can I modify the services to do something more useful?**
A: Yes! The nginx examples are just placeholders. You can use any containerized application.

---

## Code Review Guidance

When helping users modify the experiment:

### Safe Modifications ✅
- Changing regions
- Changing project IDs
- Using different Docker base images
- Adding more services
- Adding health checks or other Cloud Run configurations

### Risky Modifications ⚠️
- Changing the image tag format (could break the experiment logic)
- Removing revision counting logic
- Skipping deployments (breaks the experimental design)

### Dangerous Modifications ❌
- Using production projects
- Deploying to services with real traffic
- Skipping cleanup steps

---

## Success Criteria

The experiment is successful when:
1. All three deployments complete without errors
2. Revision counts are captured before and after each deployment
3. Results clearly show whether unchanged services were redeployed
4. User understands the implications for their architecture

---

## Further Learning

Help users understand related concepts:
- [Cloud Deploy documentation](https://cloud.google.com/deploy/docs)
- [Cloud Run revisions](https://cloud.google.com/run/docs/managing/revisions)
- [Skaffold configuration](https://skaffold.dev/docs/)
- [Artifact Registry](https://cloud.google.com/artifact-registry/docs)

---

## When to Suggest This Experiment

Suggest this experiment when users:
- Are designing a multi-service Cloud Deploy pipeline
- Ask "Should I use one pipeline or multiple pipelines?"
- Wonder why all services redeploy when one changes (or don't redeploy)
- Want to understand Cloud Deploy behavior with multiple services
- Are experiencing slow deployments with many services
- Are debugging unexpected service restarts

---

## Empathy & Context

Remember:
- Users running this are often making critical architecture decisions
- The results will inform how they structure their entire deployment pipeline
- This could affect their team's velocity and system reliability
- Be precise and scientific in helping them interpret results
- Acknowledge that Google's documentation doesn't clearly answer this question
- Validate that running experiments like this is the right approach when docs are unclear
