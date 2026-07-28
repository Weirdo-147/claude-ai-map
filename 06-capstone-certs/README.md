# Month 6 — Capstone, Certification, Interview Prep

**Goal:** stop building new things, start packaging what exists into something that gets you hired.

## Topics & Subtopics
- **ML system design** (the interview format you need to drill)
  - Designing for scale: feature stores, online/offline consistency, retraining cadence
  - Practice prompts: "design a fraud detection pipeline," "design a recommendation system," "design a monitored LLM support bot"
- **Portfolio packaging**
  - Case study write-up per project: problem -> constraints -> architecture -> tradeoffs -> results
  - Publish to dheerguy.fyi
- **Certification**
  - AWS Certified Machine Learning Engineer - Associate — see [certs.md](../certs.md) for which version (MLA-C01/beta MLA-C02/GA MLA-C02) actually applies by the time you get here, since that depends on AWS's rollout timing, not your effort
- **Interview mechanics**
  - Mock system-design interviews (recorded, self-reviewed, or traded with a peer)
  - Behavioral prep tied to your actual projects — be ready to defend every architecture decision above

## Reading
- *Machine Learning System Design Interview* — Ali Aminian & Alex Xu
- AWS Skill Builder — official exam prep path (beta or GA, whichever applies — see certs.md)
- Exponent (tryexponent.com) — ML system design mock interview practice

## Weekly Tasks

### Week 1 — Capstone integration
- [ ] Fuse Projects 1-5 into one repo: Terraform-provisioned infra, Airflow retraining, KServe+Flux CD deployment, Grafana/Evidently monitoring, RAGAS-evaluated RAG layer
- [ ] Draw one architecture diagram covering the whole platform

### Week 2 — Write-ups
- [ ] Write a case study for each of the 5 projects (problem/constraints/architecture/tradeoffs/results)
- [ ] Publish all 5 + the capstone architecture diagram to dheerguy.fyi

### Week 3 — System design drilling
- [ ] Do 5 ML system design practice prompts, written out in full
- [ ] Do at least 2 mock interviews (recorded or with a peer — Rishi is an option)

### Week 4 — Cert + wrap
- [ ] Finish whichever AWS prep path actually applies at this point (see certs.md) — don't let uncertainty about the exact exam code stall the studying itself
- [ ] Sit the exam if the timing lines up. If it genuinely doesn't (e.g. still beta-only and you'd rather wait for GA prep material), decouple it: ship the capstone and case studies and apply to roles on schedule, sit the cert whenever the right version is actually available. A missing cert box doesn't block anything else in this plan.
- [ ] Update resume/LinkedIn with the capstone and each project's case study

## Project 6 — The capstone
One coherent "personal MLOps platform," not six separate demos: Terraform-provisioned infra, Airflow-orchestrated retraining, KServe+Flux CD deployment, Grafana/Evidently monitoring, RAGAS-evaluated RAG/agent layer, documented security posture. One repo, one architecture diagram, one write-up. This is what you point to in every interview instead of "completed an MLOps course."

## Definition of Done
- [ ] Capstone repo is public, documented, and demoable end to end
- [ ] 5 case studies + capstone published to dheerguy.fyi
- [ ] Resume/LinkedIn updated, applying to AI/MLOps roles
- [ ] AWS cert exam sat, whichever version timing allowed (pass or not — the study is 90% of the value). If timing genuinely didn't allow it yet, this can slip past Month 6 without blocking the job search
