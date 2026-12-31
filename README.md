# Ziyin (Elvis) Chen

**Financial AI · Retrieval · Evaluation · AI Assurance | Hong Kong**

**No third-party validation.** In the Qwen4-based generation/judge experiments, judge and generator are the same model (Qwen4-35B-A3B).

**Evaluation framework:** [financial-rag-eval](https://github.com/ElvisChen-goodday/financial-rag-eval)

## Where does financial RAG fail?

A financial AI system can retrieve the right report, find the right table, and still produce the wrong answer.

It can also produce a convincing answer from incomplete evidence, or make a correct answer worse through unnecessary self-correction.

My work investigates where these failures originate, how to measure them, and which interventions are worth deploying.

Across five public financial benchmarks, I study five distinct failure modes in document-based AI systems.

## Five questions, five experiments

| Research question | Benchmark | Result (scale) | Key finding |
|---|---|---|---|
| 01 — Are we searching the right documents? | [FinRank](https://github.com/ElvisChen-goodday/finrank-baselines) | **R@10 Hybrid RRF 37.91 → 60.94 (+23.03pp)** with an **oracle** metadata filter (filing identity given; ticker/year/doc_type assumed known; same retrieval method before/after); reranker +2.47pp; unfiltered best 40.79; 1,185 queries / 5,230 passages | When the filing identity is known, structured priors mattered far more than a stronger reranker; 60.94 is a ceiling on ~173 candidates, not a deployable pipeline number. |
| 02 — Are we retrieving actual evidence? | [LEDGER](https://github.com/ElvisChen-goodday/ledger-eval) | **rel==2 vs rel>=1: ~12pp spread** on identical predictions; **fine-tuned R@5 42.42** on a 2,000-query subset, **selected config; exploratory** | Relevance convention and reranker quality dominate the result. |
| 03 — Are we using the right numbers? | [FinQA](https://github.com/ElvisChen-goodday/finqa-table-qa) | **61.38% strict exe / 62.74% tolerant**; dev 883; 28.5 candidate units/query; FinQANet 61.24% | Candidate-constrained program generation matched the paper baseline on the same development split. |
| 04 — When should we retrieve again? | [FinLongDocQA](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | **Tol 47.67 → 50.48 (+2.8pp); strict EM 38.17 → 40.29 (+2.1pp)**; 1,462 questions / 97 held-out companies | Selective re-retrieval improved both tolerance and strict EM. |
| 05 — Does every question need the same pipeline? | [FinDER](https://github.com/ElvisChen-goodday/finder-bench) | **38 ms median router; 88.6% numeric recall; 6.3% narrative misroute**; 679 questions; 77,082 pages | A lightweight router separated numerical and narrative questions without a heavy latency budget. |

Fixed/broken counts are metric-specific: FinLongDocQA reports **EM* 42 fixed / 0 broken**, Tol 42/1, strict EM 32/1. “0 broken” is observed in that run, not a mechanism guarantee.
† Qwen4-based generation/judge experiments use the same model for judge and generator (Qwen4-35B-A3B); FinQA uses deterministic execution scoring.
‡ LEDGER row 02: 42.42 is the selected ColBERT→CE(30) result on the same 2,000-question eval subset used for selection; exploratory, not held-out.

## What didn't work

Negative results are part of the research, not discarded experiments.

- An off-the-shelf reranker performed worse than no reranker on LEDGER.
- A self-correction pipeline reduced accuracy by 10pp in a FinLongDocQA experiment.
- Increasing the retrieval candidate pool reduced recall in FinDER.
- Additional judge-driven retries failed to improve numerical accuracy in a paired FinDER experiment.

These findings motivate a common design principle: add a component only when its contribution can be demonstrated against a relevant baseline.

## How I evaluate systems

- Define the metric and evaluation population before interpreting results.
- Separate retrieval failures from reasoning failures.
- Compare interventions against controlled baselines.
- Measure regressions alongside improvements.
- Account for latency, computational cost and evidence coverage.
- Publish negative results and document comparability limits.

## Research boundaries

**No third-party validation. Judge and generator are the same model (Qwen4-35B-A3B) in the Qwen4-based generation/judge experiments; FinQA uses deterministic execution scoring.**

These are five complementary benchmark studies, not a single production deployment. Each uses its own dataset, evaluation protocol and experimental conditions.

Results are benchmark-specific, not universal claims about all RAG systems. Implementation was AI-generated; my responsibilities included experimental design, debugging, evaluation, result verification and technical decision-making.
