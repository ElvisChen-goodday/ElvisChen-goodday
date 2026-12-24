# Ziyin (Elvis) Chen

**AI evaluation & retrieval for long financial documents — Hong Kong**

I turn "should this component be in the pipeline?" into an experiment that produces a number, and a number into a decision. Five public benchmarks, one link of the chain each — RAGAS 0.464 on FinDER, +22.6pp from metadata filtering on FinRank.

**What these repositories are.** Five measurement sets, one per link: retrieval, reranking, cell extraction, judging, orchestration. They are personal benchmarks, not an open-source project — the value is the decision trail, not the star count.

**What they are evidence of.** Defining a metric convention before quoting a number. Designing ablations that are allowed to fail. Keeping the negative results in the tree. Pricing a retrieval decision in tokens and milliseconds. Implementation is AI-generated and verified end to end by me — see *Boundaries*.

**Currently looking for.** Technical owner of retrieval and knowledge products · AI evaluation · AI audit & model risk.

---

## The five links

| Repository | Question it answers | Result (scale) | What it evidences |
|---|---|---|---|
| [finrank-baselines](https://github.com/ElvisChen-goodday/finrank-baselines) | Where is the recall ceiling? | Metadata filtering 38.3 → 60.9 R@10 (**+22.6pp**), a stronger reranker only +2.47pp (FinRank, 1,185 queries / 5,230 passages) | Knows which lever is cheap before spending on models |
| [ledger-eval](https://github.com/ElvisChen-goodday/ledger-eval) | Are the paper's Recall@k numbers reproducible under its own convention? | Counting only `rel==2` reproduces 12.9/27.9/37.0 within 1pp; counting `rel>=1` reads **12pp lower on identical predictions**. Under the paper's convention, ColBERT→CE reaches R@5 **42.42** vs the paper's best 37.0 (LEDGER, 2,000 of 10,000 queries) | Reads the definition before quoting the number |
| [finqa-table-qa](https://github.com/ElvisChen-goodday/finqa-table-qa) | Can the model be stopped from writing a bare number? | Strict exe **61.38%** vs the paper's 61.24% on the same dev 883, by constraining output to candidate-unit IDs (cells + text sentences) | Designs constraints instead of prompt-tuning |
| [finlongdocqa-rag](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | When is re-retrieval justified? | Two-state judge: Tol **47.67 → 50.48**, strict EM 38.17 → 40.29, **42 fixed / 0 broken** (1,462 questions, 97 held-out companies) | Ships a component only if it cannot break an answer |
| [finder-bench](https://github.com/ElvisChen-goodday/finder-bench) | Does routing need an LLM call? | DeBERTa-v3-small router (two variants averaged) **38 ms** median, numeric recall 88.6%, narrative misroute 6.3%; RAGAS answer_correctness **0.464** (narrative 0.461, numeric 0.481; directional vs paper 0.3006 narrative / 0.2282 numeric, see Boundaries; FinDER, 497 10-Ks / 77,082 pages / 679 held-out questions) | Puts latency and cost inside the design, not after it |

> `rel` is the TREC relevance grade in the qrels: **2 = the page that actually holds the answer**, 1 = a page that only mentions it in passing. The paper's Recall@k counts grade-2 pages as relevant; counting grade-1 as well inflates the denominator, so the same retrieval reads ~12pp lower.

## Four conclusions that transfer to any document RAG

1. **Structured priors are the biggest and cheapest lever.** Ticker/year/doc_type filtering buys +22.6pp where a stronger model buys +2.5pp.
2. **Fusion and wider pools are mostly negative.** In FinDER, RRF over dense + cross-encoder takes R@5 from 59.4% to 54.5%; widening the pool to top-100 costs 8.1pp; pre-filtering FinQA's 28.5-unit pool to 24 misses 4.4% of the gold numbers.
3. **A reranker must be fine-tuned, or not installed at all (LEDGER).** Stock Qwen3-Reranker scores R@5 21.15 against 24.26 for no reranker; fine-tuned it reaches 37.10 (+15.95pp).
4. **The bottleneck is retrieval, not generation.** Of 245 questions that triggered re-retrieval, 181 were still wrong, and in 160 of those (88.4%) the gold value was absent from the entire 20-page pool — invisible to the judge. In FinDER's numeric questions only 46% of gold pages reach top-5, and the errors are wrong row / wrong fiscal year, not arithmetic.

## Boundaries, stated up front

- **AI-assisted, human-owned.** Problem definition, metric conventions, the experimental protocol, interpretation of results and the final call on what to conclude are mine. The code is AI-generated; I review, debug and trace it, and I can defend the design of every experiment — I do not claim authorship of the code.
- **No third-party validation.** Judge and generator are the same model (Qwen4-35B-A3B). FinDER narrative answers ran a 148-word median against a ≤90-word contract and RAGAS is lenient about length, so the gap to the paper is not read as beating it.
- **Subset-scale, different conventions.** LEDGER 2,000/10,000, FinLongDocQA 1,462/7,527, FinQA dev-883 compared with the paper's dev-883 baseline (the paper's 65.05 is private test) — same-order reproductions, not SOTA claims.
- **No redistributed corpora.** Repositories carry code, aggregate metrics and per-question prediction artifacts — model answers, predicted values, ranks, and (where verification needs it) public question text or gold answers for FinQA/FinLongDocQA. Raw datasets, tables, page text and official qrels stay with their authors; each README says how to fetch them.
- **Auditable by construction.** Headline metrics are re-checked offline by a stdlib verifier in each repo, straight from the shipped per-question outputs and, for retrieval, the official qrels; no model runs during verification. RAGAS/judge scores are re-aggregated from stored per-item verdicts, not re-judged. Most rejected configurations stay in the tree with their run files; summary-only local diagnostics are marked as such.
- **Scope.** The deliverable is a measurement and its evidence trail, not a deployable service. Offline verification CI is in each repo; a serving layer, auth, monitoring and on-call remain out of scope and named rather than assumed.

---

chenziyincn@gmail.com · Hong Kong
