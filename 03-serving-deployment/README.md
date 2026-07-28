# Month 3 — Serving & Deployment on Kubernetes

**Goal:** this is where your existing K8s + Flux CD knowledge stops being "DevOps skills" and becomes "MLOps skills." Should move faster than the other months — that slack is intentional, it's where the CKA exam actually fits (see Week 1).

## Topics & Subtopics
- **Serving patterns**
  - Batch vs online/real-time vs streaming inference
  - Latency/throughput tradeoffs, model warm-up, request batching
- **Serving frameworks**
  - FastAPI for a hand-rolled model API (fast for you, full-stack background)
  - BentoML (opinionated ML-serving framework)
  - Triton Inference Server (advanced, GPU-optimized — know it exists even if not mastered)
- **Kubernetes-native model serving**
  - KServe or Seldon Core on your existing K8s knowledge
  - Autoscaling inference pods (HPA, KEDA for scale-to-zero)
- **GitOps for ML deployment**
  - Extend your existing Flux CD setup to manage model deployment manifests
  - Canary and blue-green rollout strategies for model versions
- **API layer**
  - REST vs gRPC for model APIs, request/response schema versioning

## Reading
- KServe docs (kserve.github.io) — "First InferenceService" tutorial, then canary rollout guide
- BentoML docs — Quickstart through Deployment
- *Designing Machine Learning Systems* — deployment chapters, re-read now with hands-on context
- Seldon Core docs (for comparison against KServe)

## Weekly Tasks

### Week 1 — Local cluster + first API
- [ ] Stand up k3s across your Oracle Cloud VM + DigitalOcean droplet
- [ ] Wrap the Month 2 model in a FastAPI service, containerize it
- [ ] Deploy the raw FastAPI service to the cluster manually (no GitOps yet — feel the pain first)
- [ ] Sit the CKA exam this week or next, per certs.md — this is the lightest-load month for you specifically, so this is where the exam slot actually fits without displacing new material

### Week 2 — KServe
- [ ] Install KServe on the cluster
- [ ] Deploy the model as an InferenceService
- [ ] Load test it (even a simple script hammering the endpoint) and note latency/throughput

### Week 3 — GitOps + autoscaling
- [ ] Extend your Flux CD setup to manage the InferenceService manifests — a model version bump becomes a git commit
- [ ] Add HPA or KEDA for autoscaling on request volume
- [ ] Read the canary rollout guide, implement a 10%-traffic canary step

### Week 4 — Compare + document
- [ ] Stand up the same model in BentoML as a side-by-side comparison to KServe
- [ ] Write a short comparison note: KServe vs BentoML vs raw FastAPI — when you'd pick each
- [ ] Document the full deployment flow (git commit -> Flux sync -> canary -> full rollout)

## Project 3 — Ship it to your own cluster
Package the model as a FastAPI service, deploy via KServe on your own k3s cluster (Oracle + DO), manage the whole thing through Flux CD with a 10% canary step before full rollout. Your first genuinely "MLOps engineer" artifact, not "data scientist who containerized something."

## Definition of Done
- [ ] Model deployed and reachable via KServe on your own cluster
- [ ] A model version bump is a git commit, not a manual `kubectl apply`
- [ ] Canary rollout works and you can demo rolling back a bad version
- [ ] CKA sat (pass or not — see certs.md)
