# Project queue

The queue follows the owner's brief (section 5); see `DECISIONS.md` ADR-006.
Ordering is encoded in `portfolio.yaml`; status comes from `state.json`. The
planner refines each project's scope before it starts. Repository names are
witty display names. The catalog id stays the stable key used by the scripts
(ADR-014).

| # | Title | Repo | Catalog id | Status | Demonstrates |
| --- | --- | --- | --- | --- | --- |
| 01 | Citation Needed | [CitationNeeded](https://github.com/miguelzzzzzzzz/CitationNeeded) | `production-rag-engine` | complete (v1.0.0, 2026-10-29) | RAG, chunking, embeddings, hybrid BM25 + vector search, reranking, retrieval evals, FastAPI, Docker |
| 02 | Rabbit Hole | [RabbitHole](https://github.com/miguelzzzzzzzz/RabbitHole) | `agentic-research-platform` | active (started 2026-10-30, M1 done 2026-11-08, M2 done 2026-11-16, M3 done 2026-12-03; local-first, ADR-016 note) | agents, planning, typed tool registry and routing, multi-step tool use, budgets/retries/timeouts, guardrails, cited answers, tracing, trajectory evals with fault injection |
| 03 | Trust Issues | `TrustIssues` (not created) | `llm-evaluation-lab` | queued (docs staged) | reusable LLM eval framework: JSONL datasets, multiple models/prompts, deterministic and model-based evaluators, structured-output validation, hallucination checks, latency/token/cost measurement, experiment comparison, regression detection, HTML/Markdown reports |
| 04 | Paper Trail | `PaperTrail` (not created) | `multimodal-document-intelligence` | queued | structured extraction from invoices, receipts, contracts, forms, and financial statements: classification, OCR/vision, validation, confidence scoring, JSON output, pydantic schemas, malformed-document handling, extraction-accuracy evals, API |
| 05 | Sus Transactions | `SusTransactions` (not created) | `mlops-fraud-detection` | queued | feature engineering, baseline vs XGBoost/LightGBM, experiment tracking, model versioning, inference API, Docker, CI, monitoring and drift detection; precision/recall/F1/PR-AUC/ROC-AUC and latency |
| 06 | LoRA & Order | `LoraAndOrder` (not created) | `llm-finetuning-lab` | queued | CPU LoRA on a ~0.5B model for one narrow task vs base, prompt engineering, RAG, and RAG plus LoRA; QLoRA only on labelled free-GPU runs if approved; documented data, config, hardware, and memory; only executed runs |
| 07 | Who Spent My Tokens | `WhoSpentMyTokens` (not created) | `ai-observability-platform` | queued | reusable tracing for LLM/agent apps (model, prompt version, tokens, latency, errors, retries, tool calls, cost, eval results), OpenTelemetry, structured logs, metrics, dashboards, experiment comparison |
| 08 | HNSW From Scratch | `HNSWFromScratch` (not created) | `semantic-search-engine` | queued | HNSW built from scratch, benchmarked against exact search, hnswlib, and FAISS on recall@k, query latency, build time, and memory across M/efConstruction/efSearch; metadata filtering |
| 09 | Interrupt Me | `InterruptMe` (not created) | `voice-ai-agent` | queued | audio to STT to agent/tool calling to TTS; streaming, interruption handling, session state, error recovery, end-to-end latency |
| 10 | Quant Leap | `QuantLeap` (not created) | `ai-inference-benchmark` | queued | CPU llama.cpp benchmarks across quantization, batching, and concurrency on documented hardware; TTFT, tokens/sec, memory, throughput, latency; executed runs only, no GPU results |

Planner docs (PROJECT_SPEC, PLAN, ADRs, TODO, CHANGELOG) for 03 are staged on
the box in `/workspace/p03-llm-evaluation-lab/`. 02's docs were committed as
RabbitHole's first commit on 2026-10-30. Each repository is created only when
its project starts.

## Overlap check

- 01 and 08 both retrieve text. 01 owns the RAG pipeline (hybrid BM25 + vector
  search, reranking, cited answers) on an exact index. 08 owns the ANN index
  itself: HNSW from scratch vs exact search, hnswlib, and FAISS. Hybrid search
  and query expansion were removed from 08 to avoid duplicating 01 (ADR-015).
- 01 and 02 both touch retrieval. 02 uses 01's retriever as a pinned
  dependency behind a `SearchBackend` interface (ADR-007) and measures
  orchestration, not retrieval.
- 02 and 03 both evaluate. 02's graders are specific to agent trajectories
  (tool selection, calls, citations, failure taxonomy). 03 is the general
  prompt/LLM regression framework, including judge agreement (ADR-009).
- 02 and 07 both trace. 02 writes versioned JSONL traces for its own runs.
  07 is the cross-application observability platform (OpenTelemetry, cost,
  dashboards).
- 02 and 09 are both agents. 09's distinct skills are the speech pipeline and
  real-time latency, not tool-loop design.
- 03 and 10 both benchmark. 03 measures output quality, hallucination, cost,
  and regressions of LLM apps. 10 measures CPU inference performance (TTFT,
  tokens/sec, throughput, memory) of llama.cpp across quantization, batching,
  and concurrency. 03 reports latency at one setting only (ADR-010).
- 03 and 07 both record latency, tokens, and cost. 03 does offline experiments
  on datasets. 07 instruments running applications. Binding per ADR-010:
  03's `report.json` is the only integration point.
- 06 and 01 both involve RAG. 06 uses RAG only as one adaptation strategy to
  compare against fine-tuning.
- 05 and 06 both train models. 05 is classical ML (gradient boosting) with
  MLOps around it. 06 adapts LLMs.
