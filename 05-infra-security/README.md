# Month 5 — Infra-as-Code, ML Security & Scale/Cost

**Goal:** your pentesting/OSINT background is genuinely rare in the MLOps candidate pool. This month is where that becomes a resume line, not just a hobby.

## Topics & Subtopics
- **Infra as code**
  - Terraform for provisioning ML infra (start with your own Oracle + DO + AWS free tier accounts)
  - Modularizing Terraform for repeatable dev/staging/prod environments
- **K8s at ML scale**
  - GPU scheduling and node pools (simulate at small scale on your own hardware)
  - Autoscaling with KEDA for bursty inference load
- **ML/LLM security**
  - Secrets management: SOPS or Vault for model API keys/credentials
  - Adversarial robustness basics: what adversarial examples are and why they matter — know this at the concept level, don't sink hours into building a hands-on ART test harness (see Week 3)
  - Prompt injection and jailbreak defenses for your RAG/agent stack — this is the actual differentiator this month, weight your hours accordingly
  - Model extraction and API abuse concerns
- **Cost/resource optimization**
  - Quantization (directly relevant — you're running things on 16GB VRAM), distillation
  - Spot/preemptible instances, right-sizing inference pods

## Reading
- *Terraform: Up & Running* — Yevgeniy Brikman, ch. 1-6
- OWASP Top 10 for LLM Applications (owasp.org/www-project-top-10-for-large-language-model-applications) — directly relevant given your background
- Adversarial Robustness Toolbox (ART) docs — skim only, one tutorial notebook read-through is enough (see Week 3)
- Hugging Face quantization docs (bitsandbytes, GGUF) — matches your hardware constraints

## Weekly Tasks

### Week 1 — Terraform
- [ ] Write Terraform for your existing Oracle Cloud VM (import/codify what's already running)
- [ ] Do the same for the DigitalOcean droplet
- [ ] Modularize into dev/staging-style structure, even if staging is just a second small VM

### Week 2 — Secrets + quantization
- [ ] Set up SOPS or Vault, move all API keys/credentials out of plaintext config
- [ ] Quantize a local model (GGUF/bitsandbytes), compare quality vs full-precision on your own hardware

### Week 3 — Red-team prep
- [ ] Read the full OWASP Top 10 for LLM Applications
- [ ] Skim the ART docs and read through one tutorial notebook (30-60 min, just enough to speak to it in an interview) — don't build your own adversarial-example harness, it's not where this month's leverage is
- [ ] Design a test plan against your own Month 4 RAG/agent: prompt injection, tool-access abuse, jailbreaks — put the bulk of this week's hours here instead

### Week 4 — Execute + mitigate
- [ ] Run the test plan against your own system, log every successful attack
- [ ] Implement mitigations: input sanitization, output filtering, least-privilege tool scoping
- [ ] Re-run the test plan, confirm mitigations hold
- [ ] Write a short security report (problem -> attack -> fix -> verification)

## Project 5 — Red-team your own RAG agent
Build an adversarial test harness against the Month 4 system. Attempt prompt injection, data exfiltration via tool access, and jailbreaks; log results; implement and verify mitigations. Write it up as a short security report. Almost nobody in the entry-to-mid MLOps pool does this half — it's your single highest-leverage differentiator, and now has the time budget to match.

## Definition of Done
- [ ] Core infra defined in Terraform, not click-ops
- [ ] Secrets are out of plaintext everywhere in your repos
- [ ] Security report written with at least 2 documented attack -> fix -> verify cycles
