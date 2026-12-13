# Financial-document RAG: turning every link in the chain into a decision that can be measured and falsified

*5 public benchmarks · 5 repositories · MIT-licensed code · no data redistribution · every number recomputable from `results/`*

I am not chasing a single-point SOTA. I am answering one engineering question: which link in this chain is the real bottleneck. Each of the five repositories owns one link, and the conclusions corroborate one another — **the bottleneck is retrieval, not generation; structured priors pay far more than a stronger model.**

## The five links

1. **Retrieval** ([finrank-baselines](https://github.com/ElvisChen-goodday/finrank-baselines)): four families — sparse, dense, hybrid, metadata-filtered — aligned to the paper's own metric convention, to establish where the recall ceiling is.
2. **Reranking** ([ledger-eval](https://github.com/ElvisChen-goodday/ledger-eval), shared across the whole stack): a two-stage ColBERT → cross-encoder pipeline that tests the claim "an untuned reranker is a net negative".
3. **Cell extraction and program generation** ([finqa-table-qa](https://github.com/ElvisChen-goodday/finqa-table-qa)): cell-level candidates plus A-id constraints, so the model can only cite identifiers and never write a bare number.
4. **Generation and judging** ([finlongdocqa-rag](https://github.com/ElvisChen-goodday/finlongdocqa-rag)): a two-state judge (NONE / MISSING) that re-retrieves only when an answer is provably incomplete, and repairs by union rather than replacement.
5. **Orchestration and routing** ([finder-bench](https://github.com/ElvisChen-goodday/finder-bench)): a page-level corpus plus entity resolution plus a DeBERTa router (38 ms), replacing a per-question LLM call.

## What each repository answers

| Repository | Link | Benchmark and scale | Key result |
|---|---|---|---|
| [finrank-baselines](https://github.com/ElvisChen-goodday/finrank-baselines) | Retrieval | FinRank, 1,185 queries / 5,230 passages | TF-IDF 33.01 and BM25 32.03, reproducing the paper within ±0.2pp; metadata filtering **60.94 (+20pp)**, while a stronger reranker adds only +2.47pp |
| [ledger-eval](https://github.com/ElvisChen-goodday/ledger-eval) | Reranking | LEDGER, 2,000 / 10,000 queries | ColBERT→CE R@5 **42.42**, above the paper's strongest baseline 37.0; untuned reranker 21.15 < no reranker 24.26 |
| [finqa-table-qa](https://github.com/ElvisChen-goodday/finqa-table-qa) | Cell extraction | FinQA dev 883 (paper reports test 1,147) | Strict Exe **61.38%** (FinQANet 61.24%); conditional accuracy 74.3% vs 68.3% |
| [finlongdocqa-rag](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | Judging | 1,462 questions / 97 held-out companies | Tol 47.67→**50.48**, strict EM 38.17→40.29, 42 fixed / 0 broken |
| [finder-bench](https://github.com/ElvisChen-goodday/finder-bench) | Orchestration | FinDER, 497 10-Ks / 77,082 pages / 679 questions | RAGAS answer_correctness **0.464** (narrative 0.461 vs 0.3006, numeric 0.481 vs 0.2282) |

## Four cross-repository conclusions (transferable to any document RAG)

**① Structured priors are the biggest lever, and the cheapest one.** Filtering on ticker / year / doc_type adds +20pp on FinRank, while a stronger reranker adds +2.5pp; in FinDER, an entity hit adds a 0.15 weight to that company's pages at zero model cost.

**② Fusion and wider pools are mostly negative.** RRF over dense and cross-encoder pulls R@5 down from 59.4% to 54.5% — fusion dilutes the reranker; widening the candidate pool to top-100 costs 8.1pp; FinQA has only 28.5 cells per question, and pre-filtering that pool to 24 silently drops 4.4% of the gold numbers.

**③ A reranker must be fine-tuned, or not installed at all.** Qwen3-Reranker-0.6B untuned scores R@5 21.15, below the 24.26 of taking no reranker: a generic reranker orders by semantic relevance and demotes pages that are mostly numeric tables. Fine-tuned across benchmarks, it reaches 37.10 (+15.95pp).

**④ The bottleneck is retrieval, not generation.** Of the 245 FinLongDocQA questions that triggered re-retrieval, 181 were still wrong afterwards, and in 160 of those (88.4%) the gold value was absent from the entire 20-page pool — invisible to the judge. In FinDER numeric questions only 46% of gold pages reach top-5, and the errors are wrong-row / wrong-fiscal-year, not arithmetic.

## Method and boundaries (stated up front)

- Judge and generator are the same model (Qwen4-35B-A3B), with no third-party validation; FinDER narrative answers measured a median of 148 words against a ≤90-word contract, and RAGAS is lenient about this, so the gap to the paper is not read as "beating" it.
- Scale is subset-level and the conventions differ: LEDGER 2,000/10,000, FinLongDocQA 1,462/7,527, FinQA uses dev against the paper's test — so these are same-order reproductions, not SOTA claims.
- No repository redistributes benchmark data: they contain code plus outputs that carry only `query_id` and `rank`.
- **Auditable by construction.** Nothing here is typed by hand: every metric is regenerated by script from `results/` plus the official qrels, with no model in the loop, and rejected configurations stay in the tree with their run files so the decision trail survives.
- **Scope.** The deliverable here is a measurement and its evidence trail, not a deployable service; what productionising would additionally require — CI, a serving layer, auth, monitoring, on-call — is named rather than assumed.

**One-line positioning:** what I do is not parameter tuning; it is turning "should this component be in the pipeline?" into an experiment that produces a number.

---

`chenziyincn@gmail.com` · Hong Kong
