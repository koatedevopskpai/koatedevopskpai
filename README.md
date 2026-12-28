# Koate Kpai — AI Platform & Applied AI Engineer

I build **AI that runs on production infrastructure**. My background is production cloud
platforms — Terraform infrastructure-as-code, Kubernetes (GKE / EKS / AKS + Helm),
CI/CD (Cloud Build / GitHub Actions), and cost-aware FinOps with hard budget
enforcement — and I now apply that discipline to the AI layer: **MCP integrations,
agentic workflows, RAG, retrieval evaluation and observable, human-gated automation** on
AWS, Azure, and GCP.

Current focus: **agentic AI platform engineering** — Model Context Protocol (MCP) tool
integrations, Amazon Bedrock AgentCore, LangGraph state machines with human-in-the-loop
approval, and evaluation-gated delivery. I'm also working through the **Microsoft AI-103**
(Azure AI Apps and Agents Developer) and **Claude Certified Developer (CCDV-F)** paths.

My engineering philosophy:

> **Deterministic-first, AI-on-top.** The platform and core logic must be correct,
> reproducible, observable and cost-controlled — AI enriches it, it never undermines it.

Security: each AI/agent repository includes a SECURITY.md mapping implemented controls to the OWASP Top 10 for LLM Applications (2025), with explicit residual risks.

---

## Featured — Observable Support Agent (LangGraph · FastAPI · HITL · observability)

**Repo: github.com/koatedevopskpai/observable-support-agent**

A reference build of a client-style AI support agent, demonstrated on a synthetic client:
a LangGraph state machine (triage → retrieve → draft → QA → route) grounded in the
client's knowledge base, behind a FastAPI two-step human-approval API. **Nothing is
auto-sent.**

- **Governed agent flow** — prompt-injection blocking and PII redaction run before any
  LLM call; confidence below 0.70 escalates; every `/resolve` ends in
  `PENDING_APPROVAL` or `ESCALATE`, and a separate `/approve` records `SENT` or
  `BLOCKED`.
- **Observability** — six Prometheus product metrics exposed at `/metrics`, with a
  provisioned 11-panel Grafana dashboard and an offline demo API driving a 28-ticket
  mock-client harness.
- **Tested, gated and CI-backed** — 58 offline tests with an 80% coverage floor
  (96.74% measured); CI runs ruff, pytest, a real pgvector integration test and a
  Docker build. A 30-case offline regression gate runs on every push; the live RAGAS
  faithfulness check is a manual workflow, and its measured baseline (0.756 vs a 0.90
  target) is documented.
- **Delivery pack** — PRD, business case, success criteria, case study, node-by-node
  LangGraph trace and evidence index; one-command offline demo
  (`python mock_client/run_demo.py`).

**What it does not establish:** production operation or live model quality — the demo
LLM is scripted and cost is simulated; the live RAGAS gate is currently below target.

---

## Featured — AI Platform Proof (AWS · releases, gating, token economics)

**Repo: github.com/koatedevopskpai/ai-platform-proof**

My platform-engineering flagship, and the project closest to how I want AI systems
judged: a full AI platform — TypeScript gateway, Python RAG API, .NET 8 ingestion
service, PostgreSQL/pgvector — where the claim is not that it is production software,
but that **every statement resolves to a dated receipt or is explicitly marked
unproven**.

- **Release engineering** — EC2 + Docker Compose with immutable image IDs and a checksummed
  image archive; the release receipt records source revision, configuration hash, expected and
  running image IDs and aggregated backend health. Rollback and fallback are drilled, not
  described. Parity against Amazon RDS in `eu-west-2` is verified rather than assumed — engine
  and extension versions, schema fingerprint, index definitions, result sets, plan shapes and
  scores.
- **Gating on properties, not opinions** — a candidate is promoted only if it clears structural
  predicates: a real provider call, token usage returned, an exact citation set, no forbidden
  phrase, and no truncated answer. One command runs seven suites in about four minutes.
- **Evaluation honesty** — RAGAS over the fixture set, including the finding that a judge
  scored an answer **character-identical to its source 0.333 faithful**. That result is
  published rather than buried, and it is the reason model-judged quality stays out of the
  promotion decision. The judge itself was calibrated against 48 blind human labels:
  **Cohen's kappa 0.51** (95% CI 0.27–0.75) — usable for reporting, not for gating.
- **Token economics** — every provider call emits one ledger record carrying attribution,
  measurement and the rate used, so spend is queryable by model, endpoint and named run. A
  run's spend joins to its acceptance outcome on a run label, making **cost per accepted
  answer** a measured number rather than an estimate. Unpriced calls are counted separately,
  and spend that cannot be attributed stays visible instead of being folded into a total where
  it would quietly flatter the average.
- **CI as a measured decision** — a pip cache was added, measured and removed: it hit, but the
  install time did not move. A pre-built image and `uv` were rejected with the reasons recorded,
  and run-to-run variance is documented so small deltas are not claimed as wins.

**What it does not establish:** production operation, invoice-accurate cost, or bit-identical
builds. The Helm chart and EKS environment are design-only and are not deployed; the supported
path is Compose on EC2. Synthetic data throughout.

---

## Featured — Enterprise RAG Pipeline (Azure AI Foundry)

**Repo: github.com/koatedevopskpai/enterprise-rag-pipeline**
**Series: gcp-architect-blog.web.app (foundry-rag-pipeline)**

An end-to-end RAG pipeline experiment, built the way I run everything — measurable and
cost-aware:

- **Four retrieval modes** — keyword (BM25), semantic (vectors), hybrid, and reranked
  hybrid — implemented against Azure AI Search-style candidate retrieval
- **Evaluation harness** in CI: ranking quality (**H@1, H@5, MRR, nDCG**) plus p50/p95
  latency, with results committed to version control so every change is traceable
- **Corpus generators** for *code*, *semantic* (paraphrase/trap) and *crowded*
  (near-duplicate) query sets; the saved evaluation covers 20 queries per strategy
- Findings published end-to-end in blog posts: retrieval-mode gotchas, the four-mode
  benchmark, and why **reranking wins on semantic queries — and nothing rescues a
  crowded, ambiguous corpus**

---

## Featured — kdb+ Market Data Platform (q • C++ • Java • C#)

**tickerplant → RDB → partitioned HDB → C++ feed handler → Java REST service → C# subscriber**

A bank-style market-data platform built across the languages a trading stack is actually
written in; **github.com/koatedevopskpai/kdb-portfolio**.

- **q** — tickerplant (sequence numbers, disk log, fan-out), RDB, date-partitioned splayed
  HDB, end-of-day flush and historical queries
- **C++** — a feed handler that speaks the **kdb+ IPC wire protocol directly** (no KX
  library), validated byte-for-byte against q's `-8!`
- **Java** — a Spring Boot **REST service** over the HDB using the KX Java client
- **C#** — a .NET 8 **subscriber** to the tickerplant with live per-symbol aggregation

Rigour: published benchmark figures from the project's own harness (~800k msg/s C++
serialization, ~417k rows/s end-to-end ingestion, ~91 µs IPC round-trip), plus
byte-exact and end-to-end tests, benchmarks and ADRs. These are the project's own
published figures and are not independently reproduced.

---

## Featured — Platform proofs

- **GCP Platform Proof** — GCP reference platform (TypeScript gateway, Python RAG, .NET 8,
  pgvector) with Cloud Build CI/CD, evaluation gates and a Terraform FinOps label
  taxonomy. Services and configuration are implemented; Cloud Build run receipts have
  not been independently inspected, and budget alerts cover the database instance rather
  than every resource. **github.com/koatedevopskpai/gcp-proof-platform**

The same architecture, run on two clouds, with the AWS instance documented to the receipt
level above.

---

## Repo highlights

- **Flagship AI:** `observable-support-agent`, `ai-platform-proof`, `agentic-rag-hybrid`, `llm-evals-demo`
- **Agents / orchestration:** `langgraph-incident-sentinel`, `multi-agent-optimizer`
- **RAG / retrieval:** `enterprise-rag-pipeline`, `financial-research-rag`, `azure-ai-rag-pipeline`
- **Platform / SRE / DevOps:** `gcp-proof-platform`, `aws-sre-proof`, `pulsenotify-platform`
- **Data / MLOps:** `market-data-platform`, `insightflow`
- **Quant / market data:** `quant-research-ig`, `kdb-portfolio`

---

## Blog

**gcp-architect-blog.web.app** — multi-cloud (AWS • GCP • Azure) engineering + AI blog.
Active series: *foundry-rag-pipeline* on running RAG in Azure AI Foundry; plus GCP/AWS/Azure
landing-zone and platform-engineering deep dives.

---

## Core Skills

- **AI / agentic:** MCP • Amazon Bedrock (AgentCore) • LangGraph • Azure AI Foundry / OpenAI •
  RAG & hybrid retrieval • GraphRAG (Neo4j) • reranking • evaluation (RAGAS, H@k, MRR, nDCG,
  LLM-as-judge) • guardrails • human-in-the-loop approval
- **Observability & platform:** Prometheus • Grafana • Terraform IaC • Kubernetes + Helm •
  Docker • CI/CD (GitHub Actions, Cloud Build) • FinOps (cost-allocation tagging, hard
  budgets, auto-stop guardrails)
- **GCP:** GKE • Cloud Run • BigQuery • Cloud Build • Compute Engine • Artifact Registry
- **AWS:** EKS • ECR • RDS (pgvector) • Bedrock • VPC • Budgets • IAM
- **Azure:** AI Foundry • AI Search • OpenAI • Functions • Sentinel
- **kdb+/q & market data:** tick architecture (tickerplant / RDB / HDB) • kdb+ IPC •
  partitioned time-series • qSQL • C++/Java/C# clients and services
- **Languages:** Python • TypeScript • .NET 8 (C#) • C++ • Java • q (kdb+) • SQL

---

## Certifications

**Technical — AI & Cloud:**
- **Azure AI Apps and Agents Developer (AI-103)** — *in progress*
- **Claude Certified Developer — Foundations (CCDV-F)** — *in progress*
- **AWS Certified Solutions Architect – Professional** — *in progress*
- **Google Cloud Professional Cloud Architect**
- **Azure Fundamentals (AZ-900)**

**Delivery & consulting:** PMP • PRINCE2 • Lean Six Sigma Green Belt • Certified Scrum Master


---

## Connect

**LinkedIn:** https://www.linkedin.com/in/koate-kpai-772a22432/
**Email:** koatekpai@outlook.com
**Blog:** https://gcp-architect-blog.web.app
