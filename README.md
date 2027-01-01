# Ziyin (Elvis) Chen

**Financial AI · RAG Evaluation · AI Assurance | Hong Kong**

I study where financial AI systems fail and how to tell whether a fix works. My background in automotive functional safety shapes the question I ask whenever a score improves: **Which errors did we fix, and which new ones did we introduce?**

**I treat evaluation as a localisation problem.** A score tells me how often a system failed. To find out why, I trace the evidence from the original filing to the final answer and check how that answer was scored.

[**Financial RAG Evaluation & Audit Framework**](https://github.com/ElvisChen-goodday/financial-rag-eval) · [Audit checklist](https://github.com/ElvisChen-goodday/financial-rag-eval/blob/main/checklists/audit-red-lines.md) · [Claim register](https://github.com/ElvisChen-goodday/financial-rag-eval/blob/main/templates/claim-register.csv) · [Five-project self-audit](https://github.com/ElvisChen-goodday/financial-rag-eval/blob/main/docs/case-studies.md)

The framework turns lessons from five benchmark studies into retrieval and generation scorecards, release gates, and a record of the evidence behind each claim.

## Research portfolio

| Evaluation question | My project | Benchmark | Finding |
|---|---|---|---|
| How much does knowing the filing help? | [finrank-baselines](https://github.com/ElvisChen-goodday/finrank-baselines) | FinRank | Across 1,185 queries, hybrid Recall@10 rose from **37.91% to 60.94%** with the correct ticker, year and filing type supplied. This **oracle** comparison assumes the system already knows those details. The filtered pool has ~173 candidates; 60.94 is a ceiling, not a deployable pipeline result. |
| Can a reranker find better evidence? | [ledger-eval](https://github.com/ElvisChen-goodday/ledger-eval) | LEDGER | ColBERT followed by a fine-tuned cross-encoder reached **42.42% Recall@5** under `rel == 2`. I selected and evaluated the configuration on the same 2,000 queries, so the result is **exploratory**. |
| Can a model select the right numbers and compute the answer? | [finqa-table-qa](https://github.com/ElvisChen-goodday/finqa-table-qa) | FinQA | Constraining program generation to retrieved candidates yielded **61.38% strict execution accuracy**, comparable to FinQANet’s published 61.24% on the same 883 development questions. |
| When does another search help? | [finlongdocqa-rag](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | FinLongDocQA | Selective re-retrieval improved **strict exact match by 1.98 percentage points** across 1,162 held-out questions from 97 companies (the 300-question design subset is excluded). |
| Can a lightweight router separate numerical and narrative questions? | [finder-bench](https://github.com/ElvisChen-goodday/finder-bench) | FinDER | Across 679 questions, the router identified **88.6%** of numerical questions and misrouted **6.3%** of narrative questions. Median latency was **38 ms** in a separate 210-call test. |

## How I locate failures

1. **Define what counts as correct.** Specify the scoring rule, parser, relevance threshold and evaluation population. On LEDGER, switching between `rel == 2` and `rel >= 1` shifted recall by about 12 percentage points without changing the predictions.
2. **Trace the evidence.** Work backward from the final answer. First check whether it is actually wrong under the scoring contract, then whether the output parsed and executed, then whether the required evidence reached the model's context, and only then move back through ranking, candidates, routing and parsing:

   ```text
   Final answer wrong
   ├── Measurement: is it actually wrong under the scoring contract?
   │   └── scoring rule / parser / gold / tolerance / percent convention
   ├── Output: did the answer parse and execute?
   │   └── no → output contract / parser / executor
   ├── Context: is the gold evidence in the input sent to the model?
   │   ├── yes, but the answer is wrong
   │   │   └── wrong row/year/operand or wrong program → generation
   │   └── no
   │       ├── candidate pool has it, but top-K misses → reranker / CE / depth
   │       ├── candidate pool has it, but context is truncated → token budget
   │       └── candidate pool lacks it → candidate recall
   │           ├── routing/filter removed it → route
   │           ├── retrieval missed it → retriever / query / index
   │           └── parsing lost it → corpus / table / cell parsing
   └── LLM judge (if used): calibration / what the judge can see
   ```
   On FinQA, full candidate coverage was 81.1%: coverage alone cannot tell us whether the model chose the wrong inputs or generated the wrong program. The `DVN/2007/page_58.pdf-2` trace shows why the branches matter: the final answer has `cov_full=true` and uses the correct numbers, but strict scoring fails on a ×100 percent convention; an earlier stage had `cov_full=false` and used 66 instead of 243.
3. **Test one change at a time.** Keep the baseline and questions matched. Check what the judge can actually see, count corrections and regressions, and weigh the gain against latency and context cost.

## Worked example: FinQA `DVN/2007/page_58.pdf-2`

Question: *what percentage of the total oil and gas mmboe comes from canada?*

Gold: `24.69136`. Population: FinQA dev 883. These rows are in the shipped per-question JSONs; no model was rerun.

| Stage | `cov_full` | Program | Value | Strict | Tolerant |
|---|---:|---|---:|---:|---:|
| `+ fine-tuned reranker` (`top5ft`) | false | `divide(60, 66)` | 0.9091 | wrong | wrong |
| `+ unified pool` (`unified8`) | true | `divide(60, 243)` | 0.2469 | wrong | correct |
| final (`qwen3_4b_lora_v2`) | true | `divide(60, 243)` | 0.2469 | wrong | correct |

**1. Define what counts as correct.** Under strict execution accuracy, `0.2469 ≠ 24.69136`, so the final answer is wrong. Under tolerant scoring it is correct because `0.2469 × 100 = 24.69136`. Before blaming the retriever, first decide whether the scoring contract accepts the percent convention.

**2. Trace the evidence.** In the final row, candidate coverage (`cov_full`) is true, there are 8 candidates, `used=[A1, A2]`, and the program parses and executes. The required numbers reached the model; the mismatch is a ×100 unit convention. In the earlier `top5ft` row, however, `cov_full=false` and the program uses 66 instead of 243: at that stage the evidence really did not reach the model.

**3. Test one change at a time.** Moving one stage from `+ fine-tuned reranker` to `+ unified pool` makes this question `cov_full=true` and tolerant-correct, but on all 883 questions it gives **44 strict fixes / 48 breaks** and lowers strict accuracy from **55.83% to 55.38%**. One repaired question is not evidence that the stage is better. Report paired fixed/broken before keeping a change, and test the ×100 convention as a scoring/parser decision rather than changing the retriever blindly.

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
- **Audit trail:** Each benchmark repository now links a retrospective Evaluation Card, Claim Register and G0–G5 gap audit; the cross-project index is the [five-project self-audit](https://github.com/ElvisChen-goodday/financial-rag-eval/blob/main/docs/case-studies.md) page. These are self-audits, not third-party validations.
- **Judge independence:** In the Qwen4 experiments, Qwen4-35B-A3B served as both generator and judge. FinQA uses deterministic program execution for scoring.
- **My role:** I designed the experiments, debugged the pipelines, verified the results and made the technical decisions. The implementation code was AI-generated.
