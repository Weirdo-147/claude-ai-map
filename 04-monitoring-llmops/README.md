# Month 4 — Monitoring, Observability & LLMOps

**Goal:** this is where your RAG/agent/n8n background stops being a side skill and becomes the differentiator on your resume.

## Topics & Subtopics
- **Model monitoring**
  - Data drift vs concept drift vs model decay — know the difference cold (common interview question)
  - Evidently AI for drift detection and data quality reports
- **Infra observability, applied to ML**
  - Prometheus + Grafana dashboards for latency/throughput/error rate (direct extension of your DevOps skills)
  - OpenTelemetry tracing through a model-serving request
- **LLMOps**
  - Prompt versioning — treat prompts like model artifacts, not throwaway strings
  - RAG evaluation: RAGAS — faithfulness, answer relevancy, context precision/recall
  - Vector database ops: self-host Qdrant or pgvector (perfect fit for the Hetzner box)
  - Agent orchestration at scale: LangGraph, or lean into your existing n8n skill
  - Guardrails: output validation, jailbreak/prompt-injection detection

## Reading
- Evidently AI docs + blog (evidentlyai.com/blog) — drift-detection tutorials specifically
- RAGAS documentation (docs.ragas.io)
- *Building LLM Powered Applications* — Valentina Alto (Packt), practical/engineering-first
- Chip Huyen's blog (huyenchip.com) — search her LLMOps and evaluation posts
- LangGraph docs, "Agentic RAG" tutorial

## Weekly Tasks

### Week 1 — Monitoring plumbing
- [ ] Instrument the Month 3 serving API with Prometheus metrics (latency, error rate, request volume)
- [ ] Build a Grafana dashboard on top of it
- [ ] Set up Evidently AI, generate your first drift report against the Twitter dataset

### Week 2 — Vector DB + RAG groundwork
- [ ] Self-host Qdrant or pgvector on the Hetzner box
- [ ] Export/prepare your Journally voice-journal transcripts as the RAG corpus
- [ ] Build a basic retrieval pipeline (embed -> store -> query) end to end

### Week 3 — Agent + evaluation
- [ ] Build the query -> retrieve -> summarize -> act flow in n8n
- [ ] Wire up RAGAS, score faithfulness/relevancy/context precision on a test query set
- [ ] Add prompt versioning (prompts as tracked config, not inline strings)

### Week 4 — Ship + monitor
- [ ] Add Grafana dashboard tracking RAGAS scores and retrieval quality over time
- [ ] Add a basic guardrail: reject/flag obviously malformed or unsafe outputs
- [ ] Write up: what does "drift" look like for a RAG system vs a classic model?

## Project 4 — Monitor your own life-memory system
Build a monitored RAG layer over your Journally voice-journal transcripts: self-hosted vector DB on the Hetzner box, agent workflow in n8n, Grafana dashboard for retrieval quality and drift, RAGAS scores logged per query. Most candidates show a generic PDF chatbot; you're showing a monitored, evaluated, self-hosted RAG system on your own longitudinal data.

## Definition of Done
- [ ] Grafana dashboard live for both the Month 3 model and the new RAG system
- [ ] RAGAS scores are logged automatically, not computed manually
- [ ] You can explain data drift vs concept drift with a concrete example from your own project
