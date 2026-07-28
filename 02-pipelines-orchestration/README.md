# Month 2 — Pipelines, Orchestration & CI/CD for ML

**Goal:** turn Project 1 from a one-off notebook into something that retrains itself.

## Topics & Subtopics
- **CI/CD for ML** (different from app CI/CD — data + model artifacts, not just code)
  - GitHub Actions for retrain-on-new-data triggers
  - Data validation tests, model quality gates (not just unit tests)
- **Workflow orchestration**
  - Prefect (lighter, Python-native) vs Apache Airflow (industry-standard, learn this one — most JDs name it)
  - DAG design: retries, backfills, sensors
- **Containerization for ML**
  - Multi-stage Docker builds: heavy training image vs slim inference image
  - Reproducibility: pinning CUDA/driver versions, lockfiles
- **Model packaging**
  - ONNX (framework-agnostic export), TorchScript
- **Feature stores (intro)**
  - Feast — self-hosted, growing job requirement

## Reading
- Airflow official docs, "Data Pipelines with Apache Airflow" (Manning) ch. 1-6
- Full Stack Deep Learning — fullstackdeeplearning.com (pipelines & infra modules)
- Feast docs — docs.feast.dev, read end to end once
- mlops.community blog — CI/CD and orchestration tags

## Weekly Tasks

### Week 1 — Airflow up and running
- [ ] Install Airflow on your Oracle Cloud VM
- [ ] Build a trivial DAG (3 tasks, linear dependency) to learn the mechanics
- [ ] Read Airflow docs on retries, backfills, sensors
- [ ] Add a sensor-based DAG that waits on new data before running

### Week 2 — CI/CD for the model
- [ ] Write data validation tests (schema, null checks, range checks) for the Twitter dataset
- [ ] Write a "model quality gate" test: fail CI if new model underperforms the current one
- [ ] Set up GitHub Actions: run tests on every push, build Docker image on merge to main
- [ ] Split Dockerfile into multi-stage build (training image vs slim inference image)

### Week 3 — Feature store + packaging
- [ ] Self-host Feast, define one feature view for the Twitter data
- [ ] Export the Month 1 model to ONNX, confirm inference still matches
- [ ] Read Feast docs fully, note where it would/wouldn't help at your current scale

### Week 4 — Wire it into Project 2
- [ ] Airflow DAG: pull new post data weekly -> retrain -> log to MLflow -> compare to current champion model -> promote if better
- [ ] GitHub Actions: test suite + image build on every push
- [ ] Document the full pipeline in a diagram (even a hand-drawn one, photographed)
- [ ] Start CKA prep in parallel with the above — killer.sh practice exams + a skim of the CKA curriculum. This is exam-format practice on material you already know, not new learning; budget ~3-4 hrs total across the month, not a whole extra week (see certs.md)

## Project 2 — Automate the retraining loop
Make the Month 1 model self-updating: Airflow (on your Oracle Cloud VM) retrains weekly, only promotes a new version if it beats the current one on held-out data. GitHub Actions runs tests and builds images on every push. This is the exact thing every MLOps interview asks about.

## Definition of Done
- [ ] A scheduled DAG that retrains, evaluates, and conditionally promotes a model with no manual step
- [ ] CI pipeline blocks a bad model from being promoted (test this by intentionally breaking something)
- [ ] You can explain the difference between app CI/CD and ML CI/CD out loud, unprompted
