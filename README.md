# Ziyin (Elvis) Chen

**Financial AI · RAG Evaluation · AI Assurance | Hong Kong**

I study where financial AI systems fail and how to tell whether a fix works. My background in automotive functional safety shapes the question I ask whenever a score improves: **Which errors did we fix, and which new ones did we introduce?**

**I treat evaluation as a localisation problem.** A score tells me how often a system failed. To find out why, I trace the evidence from the original filing to the final answer and check how that answer was scored.

[**Financial RAG Evaluation & Audit Framework**](https://github.com/ElvisChen-goodday/financial-rag-eval) · [Audit checklist](https://github.com/ElvisChen-goodday/financial-rag-eval/blob/main/checklists/audit-red-lines.md) · [Claim register](https://github.com/ElvisChen-goodday/financial-rag-eval/blob/main/templates/claim-register.csv)

The framework turns lessons from five benchmark studies into retrieval and generation scorecards, release gates, and a record of the evidence behind each claim.

## Research portfolio

| Evaluation question | My project | Benchmark | Finding |
|---|---|---|---|
| How much does knowing the filing help? | [finrank-baselines](https://github.com/ElvisChen-goodday/finrank-baselines) | FinRank | Across 1,185 queries, hybrid Recall@10 rose from **37.91% to 60.94%** with the correct ticker, year and filing type supplied. This **oracle** comparison assumes the system already knows those details. The filtered pool has ~173 candidates; 60.94 is a ceiling, not a deployable pipeline result. |
| Can a reranker find better evidence? | [ledger-eval](https://github.com/ElvisChen-goodday/ledger-eval) | LEDGER | ColBERT followed by a fine-tuned cross-encoder reached **42.42% Recall@5** under `rel == 2`. I selected and evaluated the configuration on the same 2,000 queries, so the result is **exploratory**. |
| Can a model select the right numbers and compute the answer? | [finqa-table-qa](https://github.com/ElvisChen-goodday/finqa-table-qa) | FinQA | Constraining program generation to retrieved candidates yielded **61.38% strict execution accuracy**, comparable to FinQANet’s published 61.24% on the same 883 development questions. |
| When does another search help? | [finlongdocqa-rag](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | FinLongDocQA | Selective re-retrieval improved **strict exact match by 2.12 percentage points** across 1,462 questions from 97 held-out companies. |
| Can a lightweight router separate numerical and narrative questions? | [finder-bench](https://github.com/ElvisChen-goodday/finder-bench) | FinDER | Across 679 questions, the router identified **88.6%** of numerical questions and misrouted **6.3%** of narrative questions. Median latency was **38 ms** in a separate 210-call test. |

## How I locate failures

1. **Define what counts as correct.** Specify the scoring rule, parser, relevance threshold and evaluation population. On LEDGER, switching between `rel == 2` and `rel >= 1` shifted recall by about 12 percentage points without changing the predictions.
2. **Trace the evidence.** Check whether the candidate pool contains the required evidence, whether it survives ranking and reaches the model, and whether the answer parses and scores correctly. On FinQA, full candidate coverage was 81.1%. Coverage alone cannot tell us whether the model chose the wrong inputs or generated the wrong program.
3. **Test one change at a time.** Keep the baseline and questions matched. Check what the judge can actually see, count corrections and regressions, and weigh the gain against latency and context cost.

## Case study: Where should the next fix go?

In [FinLongDocQA](https://github.com/ElvisChen-goodday/finlongdocqa-rag), a judge reads **the question and the answer, not the retrieved pages**. It can flag a missing answer component and trigger another search. It cannot verify that the pages support the answer.

### Did selective re-retrieval help?

I compared the same 1,462 questions before and after the intervention. The last column uses a two-sided exact McNemar test on paired outcomes.

| Scoring rule | Before | After | Fixed | Broken | *p* |
|---|---:|---:|---:|---:|---:|
| Strict exact match | 38.17% | 40.29% | 32 | 1 | 7.9 × 10⁻⁹ |
| Numerical tolerance | 47.67% | 50.48% | 42 | 1 | 1.0 × 10⁻¹¹ |
| Legacy `EM*` | 50.34% | 53.21% | 42 | 0 | 4.5 × 10⁻¹³ |

The legacy rule rounds to the reference answer’s decimal precision. **“Zero regressions” describes that rule on this run.** Both other rules detected a regression.

### What remained unresolved?

```text
1,462 questions
├── 1,217 did not trigger another search
└──   245 triggered another search
      ├──  64 ended correct under EM*
      └── 181 ended incorrect under EM*
          ├── 160 (88.4%) reference value absent from the 20-page pool
          └──  21 (11.6%) reference value present in the pool
```

The **88.4%** applies only to the 181 unresolved cases above. A calculated answer may never appear verbatim in a report, so an absent value alone does not prove a retrieval failure.

**My next test:** check whether the pages contain the operands needed to compute each answer. Correcting all 21 value-present cases without introducing new errors would add about 1.4 percentage points across the full evaluation set. Auditing the other 160 would tell me whether to expand retrieval or improve reasoning over evidence already available.

## Engineering trade-offs

| Experiment | What happened | Decision |
|---|---|---|
| LEDGER · Reranking | With the same fusion baseline, Recall@5 fell from **24.26% to 21.15%** after adding an off-the-shelf cross-encoder. | Test the stock and fine-tuned models separately against no reranking. |
| LEDGER · Context budget | On 100 paired questions, accuracy within ±1% was **90% with full reports vs 71% with five pages**. The paired bootstrap 95% interval for the gap was 10–29 percentage points. | Measure the accuracy cost before reducing context. |
| FinDER · Retries | A judge triggered 47 retries on 105 numerical questions. Three answers improved and six worsened; tolerance accuracy moved from **26.7% to 23.8%** (*p* = 0.51). | Keep the cheaper default. The paired test found no statistically significant improvement. |

Two notes on the table:

- The **LEDGER · Context budget** check is an internal paired comparison on the first 100 questions of the same 2,000-question subset; its five-page arm uses the configuration selected on that subset.
- The **FinDER · Retries** row is a **local diagnostic**: the raw rerun files are not shipped, so it cannot be independently recomputed from the repository JSONs.

## Evidence and limitations

- **Scope:** Five separate benchmark studies, not one production deployment. The framework summarises these studies and introduces no additional results.
- **Verification:** Each benchmark repository includes `verify_results.py` and a GitHub Actions workflow. They check selected claims against published artifacts without rerunning the full experiments. There has been no independent third-party validation.
- **Judge independence:** In the Qwen4 experiments, Qwen4-35B-A3B served as both generator and judge. FinQA uses deterministic program execution for scoring.
- **My role:** I designed the experiments, debugged the pipelines, verified the results and made the technical decisions. The implementation code was AI-generated.
