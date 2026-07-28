# Hardware Guide — Do You Need a Machine, and What to Buy

## The short answer
You don't need a GPU machine for Months 1-2 — that work is CPU-bound (classical ML, pipelines, orchestration). Rent cloud GPU by the hour when you need one before then. Build the local machine around Month 3-4, once you actually know what you're using it for. That's a better sequence than buying first and discovering the workload doesn't match the hardware.

## Before you buy: cloud GPU rental (Months 1-3ish)
- **RunPod, Vast.ai** — rent an RTX 4090/3090 by the hour, roughly $0.20-0.50/hr for consumer-grade cards, pay only while training
- **Google Colab** (free tier, or Pro at ~$10/mo) for quick experiments
- Use this for early deep-learning experiments in Month 1, and for any fine-tuning run in Months 4-5 that's bigger than your local card can handle
- This is also just accurate MLOps practice — most production teams rent GPU capacity too, they don't all own racks

## Why a desktop, not a laptop upgrade
Your laptop (i5 12th gen, 16GB RAM) has no discrete GPU slot — laptops mostly can't take a real GPU upgrade. eGPU enclosures exist but cost ~₹25-30k for the enclosure alone before you've bought a GPU, and add latency that isn't worth it for training. A small dedicated desktop is the right move, and it fits your self-hosting instincts well: it becomes a permanent node in your homelab, alongside the Oracle Cloud VM, DigitalOcean droplet, and Hetzner box.

## Recommended build — ₹50k-90k budget, buy around Month 3-4

**GPU (the only component that really matters for AI work):**
- **RTX 4060 Ti 16GB** — launched around ₹43,000-47,000; widely stocked, proven. Good default if it's still the cheaper of the two when you actually buy.
- **RTX 5060 Ti 16GB** — launched at a similar ~₹47,000, Blackwell architecture, ~55% more memory bandwidth than the 4060 Ti (448 GB/s vs 288 GB/s), noticeably faster token generation. As of July 2026, real India retail listings (Amazon, Computech, PrimeABGB, MD Computers) are mostly showing **₹60,000-70,000** for this card — prices have drifted up well past the launch number, so budget toward the higher end rather than anchoring on the original ₹47k figure.
- Skip the 8GB versions of either card entirely. For AI work VRAM capacity matters more than clock speed, and 8GB caps you at small models with no room to grow.
- What 16GB gets you in practice: comfortably running quantized 7-14B models (Llama 3.x, Phi-4, Gemma, Mistral) at Q4 — covers your RAG/agent local-inference needs from Month 4 onward.

**Rest of the build (~₹35-40k, keeps total around ₹80-90k with the GPU above):**
- CPU: Ryzen 5 7500F or Intel i5-12400F — ~₹12,000-14,000 (no need for an expensive CPU, the GPU does the AI work)
- Motherboard: budget B650/A620 (AMD) or B760 (Intel) — ~₹8,000-10,000
- RAM: 32GB DDR5 if the budget stretches, 16GB minimum to start (add a second stick later) — ~₹6,000-10,000
- Storage: 1TB NVMe SSD — ~₹5,000
- PSU: 650W 80+ Bronze — ~₹4,000-5,000
- Case + fans: ~₹3,000-4,000

**Alternative if you want more VRAM and are OK buying used:** a secondhand RTX 3090 (24GB) sometimes shows up around ₹55,000-70,000 in India and gives real fine-tuning headroom beyond pure inference. Only go this route if you can physically test before paying, or buy from a trusted local store rather than an anonymous listing — used-GPU warranty risk in India is real.

## NVIDIA vs AMD vs a tiny unified-memory build
Since this comes up a lot — the short version, checked against 2026 sources:

- **NVIDIA is still the right default for you specifically.** CUDA remains the path of least resistance for the exact stack you'll use — PyTorch, HuggingFace, vLLM, and anything that mirrors SageMaker workflows. AMD's ROCm has genuinely closed most of the gap (ROCm 7.x gets Ollama/llama.cpp/vLLM working, and a Radeon RX 7900 XTX runs quantized Llama 3 8B at roughly 75-85% of an RTX 4090's tokens/sec) — but it still means extra setup friction and less overlap with what you'll touch on AWS, which is CUDA-based end to end. With 10-15 hrs/week, that friction is real opportunity cost.
- **AMD is a legitimate option if budget is the binding constraint** — specifically the RX 7900 XTX (24GB, roughly half an RTX 4090's price for the same VRAM). But that card is really a fine-tuning/training play, not what Months 3-4 inference workloads need, and it works against the NVIDIA-alignment point above. Not recommended for this plan.
- **Tiny unified-memory mini-PCs** (AMD Strix Halo machines like the Framework Desktop or GMKtec boxes, 96GB+ unified memory) are a real emerging category in 2026 — they let you load much bigger models than 16GB VRAM allows, in a small, low-power box. Tradeoff: unified memory bandwidth is slower than dedicated GDDR7, so generation is noticeably slower than a discrete GPU at the same model size, and the driver/software path is even less trodden than ROCm-on-desktop. Interesting to watch, but skip it here — you want a boring, well-supported dev box for Months 3-6, not a hardware bet.
- **Net: the RTX 4060 Ti / 5060 Ti 16GB plan above still stands.**

## Where to check current prices (you're in Chennai)
- Amazon.in / Flipkart — prefer GST-invoice sellers specifically, makes warranty claims smooth
- MD Computers, PrimeABGB, Vedant Computers — reliable online PC part retailers, GST invoice standard
- Ritchie Street, Chennai — worth walking through once you're ready to buy for local pricing/negotiation, but verify GPU authenticity carefully before paying

## One honest caveat
GPU prices move constantly and 16GB-card stock is genuinely patchy in India. Every number above is "expect roughly this" — verify on the actual day you're about to buy, not now. The July 2026 numbers in this doc are already a good example: the 5060 Ti's real street price has moved noticeably above its launch price.
