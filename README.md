# Ziyin (Elvis) Chen

**Financial AI · Retrieval · Evaluation · AI Assurance | Hong Kong**

**Evaluation framework:** [financial-rag-eval](https://github.com/ElvisChen-goodday/financial-rag-eval)

## Where does financial RAG fail?

A financial AI system can retrieve the right report, find the right table, and still produce the wrong answer.

It can also produce a convincing answer from incomplete evidence, or make a correct answer worse through unnecessary self-correction.

My work investigates where these failures originate, how to measure them, and which interventions are worth deploying.

Across five public financial benchmarks, I study five distinct failure modes in document-based AI systems.

## Five questions, five experiments

| Research question | Benchmark | Key finding |
|---|---|---|
| 01 — Are we searching the right documents? | FinRank | With known filing metadata, filtering improved Recall@10 by 22.6pp, compared with 2.47pp from adding a reranker. |
| 02 — Are we retrieving actual evidence? | LEDGER | Changing the relevance definition shifted recall by approximately 12pp on identical predictions. Fine-tuned reranking reached R@5 of 42.42 on a 2,000-query subset. |
| 03 — Are we using the right numbers? | FinQA | Candidate-constrained program generation achieved 61.38% strict execution accuracy, comparable to FinQANet's 61.24% on the same development split. |
| 04 — When should we retrieve again? | FinLongDocQA | Selective re-retrieval improved numerical tolerance accuracy by 2.8pp and strict EM by 2.1pp across 1,462 questions. |
| 05 — Does every question need the same pipeline? | FinDER | A lightweight router separated numerical and narrative questions in 38 ms median latency, achieving 88.6% numerical recall across a benchmark built on 77,082 pages. |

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

These are five complementary benchmark studies, not a single production deployment. Each uses its own dataset, evaluation protocol and experimental conditions.

Results are benchmark-specific, not universal claims about all RAG systems. Implementation was AI-generated; my responsibilities included experimental design, debugging, evaluation, result verification and technical decision-making.
