# Plan Review — July 2026

Went back through all 6 months end to end because a fair question came up: was this plan actually good, or just confident-sounding? Straight answer below, plus what changed as a result.

## What's genuinely solid
- The sequencing is right: foundations -> pipelines -> serving -> LLMOps -> security -> capstone builds on itself instead of being six disconnected topics.
- It correctly leans into your existing strengths (K8s/Flux CD in Month 3, RAG/agents/n8n in Month 4, pentesting in Month 5) instead of treating you like a blank-slate junior. Month 3 calling itself out as "should move faster" is honest, not padding.
- The "one platform, not six demos" capstone framing is the right call for interviews — recruiters have seen a hundred Titanic notebooks and approximately zero self-hosted, monitored RAG systems with an attached security report.
- Building every project on your own real data (Twitter growth, Journally transcripts) instead of Kaggle datasets is the single best decision in the whole plan.

## Where it was weaker than it should've been (the actual roast)
1. **Zero buffer, six months straight, on top of a full-time job.** Every month assumes 4 clean weeks at 10-15 hrs. Real weeks include sick days, work crunch, a broken homelab VM at 11pm. A plan with no slack isn't ambitious, it's brittle — one bad week and the whole downstream schedule is already wrong. Fixed by calling this out explicitly in the main README instead of pretending it won't happen.
2. **CKA was recommended in certs.md but never actually scheduled anywhere.** certs.md said "do CKA around Month 2-3" and then no month's weekly tasks mentioned it — the kind of gap that's easy to miss when a plan is generated in one pass and not read back end-to-end against itself. Added explicit tasks in Months 2 and 3.
3. **Month 6 was the most overloaded month, and it collided with a real AWS scheduling problem.** Fusing 5 projects into one capstone, writing 5 case studies, publishing a site, drilling 5 system-design prompts, running 2 mock interviews, finishing cert prep, AND sitting the exam — in 4 weeks — was already tight before any research. Then the cert-timeline check (see certs.md) found MLA-C02 is beta-only through the rest of 2026 with delayed scoring, and standard GA isn't expected until early 2027. The plan's original Week 4 task ("sit the exam") wasn't reliably going to be true on the date this plan implied. Fixed by decoupling "capstone finished" from "cert sat" so a scheduling wrinkle outside your control doesn't block the rest of the month.
4. **Month 5's Adversarial Robustness Toolbox task was academic weight, not resume weight.** ART-based adversarial-example testing is genuinely interesting but it's research territory, not what differentiates an MLOps candidate. The plan's own text identifies the actual differentiator as the prompt-injection/jailbreak red-team project. Trimmed ART to "know it exists, skim it" and gave the reclaimed time back to the red-team project.
5. **Hardware timing was vague ("Month 3-4") when Month 4 is where a GPU actually becomes load-bearing** (local 7-14B inference for the RAG project). Tightened to "buy end of Month 3, have it in hand by Month 4" in hardware.md.

## What didn't need fixing
Months 1, 2, and 4's core technical content — reading picks, tool choices (MLflow/DVC/Airflow/Feast/Qdrant/RAGAS), and each Definition of Done — held up under a second read. No changes made there.

**Net: this was a good plan with a few real gaps, not a plan to throw out.**

## Changelog
- `certs.md` — rewrote the AWS cert section with the actual beta/GA timeline
- `hardware.md` — refreshed GPU pricing, tightened buy-by timing, added an NVIDIA vs AMD vs mini-PC comparison
- `reading-list.md` — added *AI Engineering*, *Kubernetes Patterns*, *Building ML Powered Applications*, three blogs
- `02-pipelines-orchestration/README.md` — added CKA prep task
- `03-serving-deployment/README.md` — added CKA exam-sitting task
- `05-infra-security/README.md` — trimmed ART scope, redirected time to the red-team project
- `06-capstone-certs/README.md` — decoupled "capstone done" from "cert sat," added buffer language
- `README.md` — added a no-buffer callout and linked this doc
