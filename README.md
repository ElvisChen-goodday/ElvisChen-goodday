# Financial document RAG — reproduction, ablations, negative results

I build and evaluate retrieval → rerank → answer pipelines over SEC filings and annual
reports. Each repository below reproduces a published benchmark **on that benchmark's own
metric convention**, then isolates where the pipeline actually loses points. Every repo
ships the per-question outputs, the diagnostic scripts, and the attempts that failed.

If you open only one: [**ledger-eval**](https://github.com/ElvisChen-goodday/ledger-eval) —
it is where the reproduction-first discipline that the other four rely on is demonstrated
end to end.

| Repository | Task | Headline |
|---|---|---|
| [**ledger-eval**](https://github.com/ElvisChen-goodday/ledger-eval) | Two-stage ColBERT → cross-encoder page retrieval on LEDGER annual reports | R@5 **42.4** vs the paper's strongest baseline 37.0 — after reproducing their ColBERT to within 1pp on all three recall points. A fine-tuned reranker is worth **+15.95pp**; an untrained one is 3.1pp *worse than none* |
| [**finder-bench**](https://github.com/ElvisChen-goodday/finder-bench) | Page-level RAG on FinDER — 497 10-Ks → 77,082 pages / 54,413 tables | RAGAS `answer_correctness` **0.464** over 679 held-out questions from 30 unseen companies (paper: 0.3006 narrative / 0.2282 numeric), with our own metric implementation audited to be 0.103 looser than stock |
| [**finlongdocqa-rag**](https://github.com/ElvisChen-goodday/finlongdocqa-rag) | Long-report numerical QA with a two-state answer judge (NONE / MISSING) | Tol **47.67 → 50.48**, strict EM **38.17 → 40.29** on 1,462 questions — **42 fixed, 0 broken** |
| [**finqa-table-qa**](https://github.com/ElvisChen-goodday/finqa-table-qa) | FinQA table QA: cell retrieval → A-id constrained program generation → execution | Strict execution accuracy **61.38%** on dev 883, vs FinQANet's 61.24% on test 1,147 — a different split, so read as parity, not a win |
| [**finrank-baselines**](https://github.com/ElvisChen-goodday/finrank-baselines) | SEC-filing retrieval: sparse/dense → hybrid → metadata filtering → provenance rerank | Recall@10 **64.5**; metadata filtering alone is **+20pp**, swapping the embedding model is **+2.5pp** |

## How these were measured

- **Reproduce the convention before comparing.** LEDGER's `Recall@k` counts primary-source
  pages only (`rel == 2`); under `rel ≥ 1` the same predictions score ~12pp differently —
  enough to turn a 5pp lead into a 7pp deficit. The convention is stated next to every number,
  and improvements are only claimed after the baseline lands within a point of the paper's.
- **Comparisons only where both sides share a metric.** Our batched RAGAS faithfulness
  implementation measures ~0.103 looser than stock `ragas`, so 0.905 ≈ 0.80 on the official
  scale — on par with the paper, not ahead, and said so in the README.
- **Ablate until the failure mode has a name.** Ledger: Hit@50 94.3% but Recall@10 60.9% means
  the loss is in ranking, not recall. FinQA: retrieval is 7–10pp behind the paper while
  conditional accuracy is 6pp ahead — the two cancel end to end.
- **Publish what didn't work.** Replacing retrieved pages instead of unioning them (−2.0pp),
  RRF fusion over BM25 + dense (0.4pp *below* dense alone), an off-the-shelf reranker on
  numeric tables.

## Reproducibility

Benchmark corpora, labels and model weights are not redistributed here — those licences are
theirs. Each repo lists the fetch command, the pinned inputs, and a rescoring step that
recomputes every reported number from published rankings plus the official qrels, with no
model in the loop.

---

`chenziyincn@gmail.com` · Hong Kong
