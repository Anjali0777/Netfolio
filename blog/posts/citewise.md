---
title: Citewise
---

## Why I built this

This week's project isn't tied to a news event. It's about a problem every company building an internal assistant hits: "chat with your documents." Most demos cut files into fixed-size pieces, embed them, and hand the top few to an LLM. When the answer comes back wrong, the model usually isn't the problem. Retrieval is: the passage with the answer never reached the prompt, or it arrived cut in half. An assistant over policies, runbooks or specs also has to show *where* each answer came from, and say "not found" rather than guess.

So I set out to measure three things:

1. How often does the passage containing the answer actually reach the LLM's context?
2. Which pipeline choices move that number, at a fixed context budget?
3. Can every answer be traced to an exact span of a source document?

## The engineering problem

The constraint that makes this hard is the **context budget**. You can always find the answer by stuffing in more text, but that costs tokens and buries the answer in noise. So every comparison here is at the same budget: chunks are taken in rank order until **300 words** are used. That stops a pipeline from winning just by using bigger chunks.

For data, I used SQuAD v1.1, which has 10,570 questions about 48 Wikipedia articles, each with the exact character span of its answer. I joined each article into **one long document** of about 5,300 words. The retriever then has to find the right passage *inside* a long document, as it would in a policy library, instead of picking from pre-cut paragraphs. A retrieved chunk only counts if it comes from the right document and contains the *whole* answer span. A chunk that mentions "Denver" for the wrong reason doesn't count.

I tuned parameters on questions from the even-numbered articles and report results on the **5,173 held-out questions** from the odd-numbered ones, always searching all 48 documents.

## First attempt

The baseline is the standard tutorial pipeline: fixed 200-word chunks ranked by TF-IDF.

- **It got the answer passage into the 300-word budget only 55.5% of the time.**
- I ran the same extractive answer step on every pipeline's context, as a stand-in for an LLM. Its chosen sentence contained the answer 48% of the time.

The failure mode is easy to see once you look. A 200-word window that starts mid-paragraph often holds the end of one topic and the start of another. It scores moderately for both and well for neither. When the answer sits at the boundary, it's split across two chunks, and neither contains the full answer. Adding 50 words of overlap between chunks helped a little (59.5%) but made 32% more chunks.

## The better design

Four changes, each measured on its own:

- **Structure-aware chunking.** A chunk never crosses a paragraph boundary and never cuts a sentence, and long paragraphs overlap by one sentence. Every chunk keeps its exact character offsets, so a citation points at the original words. **This was the biggest single win: +24 points** at the 300-word budget.
- **BM25 instead of TF-IDF.** It adds term-frequency saturation and length normalisation, which matter when chunk lengths vary. That gave **+10 points, and it was nearly 4× faster.** I implemented it on a sparse matrix, so it needs no search engine.
- **Title headers.** Each chunk is indexed as "document title. chunk text", so a paragraph that never names its topic still matches questions about it. The gain was small but consistent.
- **Citation validation.** The LLM gets numbered sources and must cite them as `[n]`. Citations to sources it wasn't given are stripped, and an answer with no valid citation is thrown out in favour of an extractive fallback, which returns the best-matching source sentence word for word. If retrieval is weak, the answer is "I couldn't find this in the indexed documents."

The grounding rule fits in one sentence: **an uncited claim can't be checked, so it isn't shown.** The fallback can be wrong, but since it's a verbatim source sentence it can't invent facts.

The LLM is passed in as a function, so the grounding logic is tested without an API key. The test suite (367 tests) checks:

- **Chunk offsets** reproduce the source text exactly, over 300 random documents.
- **BM25 scores** match a brute-force implementation of the formula to 1e-9.
- **Citations** to unknown sources are stripped.
- **API answers** cite a span whose start and end reproduce the source text exactly.

## Results

Here are the held-out results, on 5,173 questions:

| Pipeline | Recall@1 | Recall@5 | Recall @ 300 words | Answer sentence found | ms/query |
|---|---:|---:|---:|---:|---:|
| A. Naive: 200-word chunks, TF-IDF | 55.3% | 82.6% | 55.5% | 48.0% | 1.22 |
| B. + 50-word overlap | 59.4% | 85.2% | 59.5% | 51.6% | 1.40 |
| C. Structured chunks, TF-IDF | 63.8% | 85.3% | 79.5% | 65.8% | 1.46 |
| D. Structured chunks, BM25 | 79.2% | 92.6% | 89.2% | 71.9% | 0.38 |
| E. Dense retrieval (LSA) only | 44.4% | 69.8% | 62.3% | 52.6% | 3.31 |
| F. Hybrid BM25 + LSA | 73.6% | 90.9% | 86.3% | 70.1% | 3.78 |
| **G. Structured + title headers, BM25** | **79.3%** | **92.9%** | **89.7%** | **72.2%** | **0.38** |

At the same 300-word budget, the answer passage reaches the model **89.7%** of the time, up from 55.5%. It's also the fastest pipeline measured, at 0.38 ms per query.

## Tradeoffs and what I'd do at scale

The result I'd flag first is the one that went against the trend. **Dense retrieval made things worse,** both alone (row E) and fused with BM25 (row F). I used LSA as a stand-in for a neural embedding model so the benchmark could run offline and for free, but LSA isn't one. It squeezes the vocabulary into 256 topics, so "1905" and "1906", or two people in the same field, end up close together. It finds the right *topic* and loses the right *passage*. Hybrid search is worth it with a strong embedder, so I kept the fusion code as the place to plug one in. The default stays BM25, and I didn't claim a gain I couldn't measure.

Two things I tried and dropped: a sentence-level reranker (+0.9 recall@1 before title headers, nothing after) and blending document-level BM25 into chunk scores (+0.6 at best). Neither earned its complexity.

The honest limits:

- **SQuAD favours keyword matching.** Its questions were written by people looking at the passage, so they share a lot of wording with it. On paraphrased enterprise questions, a neural embedder would likely matter more.
- **The LLM path is tested but not benchmarked.** It's unit-tested with a stub, but answer correctness and citation faithfulness with a real model aren't measured yet.
- **The index lives in memory** and rebuilds after each added document. That's fine for thousands of documents but not millions.

At 10× scale, I'd rebuild the BM25 matrix incrementally instead of on every add. At 100×, I'd move the index to Postgres full-text search or OpenSearch, and put a neural embedder with an approximate-nearest-neighbour index behind the existing fusion step. The chunking and citation logic wouldn't change.

## What I'd do next

- **Plug in a neural embedding model** behind the hybrid retriever and rerun the table.
- **Benchmark real LLM answers** for correctness and citation faithfulness.
- **Persist the index** in SQLite or Postgres with pgvector, with incremental updates.

The code, benchmark and design doc are in the [repo](https://github.com/Anjali0777/citewise). Data: SQuAD v1.1 (Rajpurkar et al., 2016), CC BY-SA 4.0.

Built with AI pair-programming (Claude); I reviewed the design, tests and results.
