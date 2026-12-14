---
title: Ratestream
---

## What happened

On 7 December 2026, the updated federal Transparency in Coverage rules took effect. Health plans have had to publish their negotiated rates as machine-readable files since 2022. In finalizing the update (CMS-9882-F, 5 October), the agencies were blunt about why that data has been hard to use. The [CMS fact sheet](https://www.cms.gov/newsroom/fact-sheets/transparency-coverage-final-rules-cms-9882-f) lists "inaccessibility due to the large size of the machine-readable files" first among the barriers.

The fixes include one in-network rate file per provider network instead of per plan, JSON only, and a new attestation. A CEO, president or designated senior official must now certify each file as "true, accurate, and complete". As [Insurance Business](https://www.insurancebusinessmag.com/us/news/benefits/new-tic-rules-put-selfinsured-plan-sponsors-on-the-hook-for-data-accuracy-600122.aspx) pointed out on 7 December, self-insured plan sponsors stay responsible even when a vendor builds the file.

That last part caught my attention. Signing that a multi-gigabyte JSON file is accurate implies someone actually checked all of it. So the question I wanted to answer: how do you read, validate and query one of these files on an ordinary machine?

## The engineering problem

An in-network rate file is one giant JSON object with:

- top-level reporting fields;
- a `provider_references` array that maps ids to provider groups (lists of NPIs plus a tax ID);
- an `in_network` array with one element per billing code, each holding negotiated rates.

Two things make these files hard:

1. **Repetition.** A negotiated rate can name its providers inline instead of by reference, so the same long NPI lists get copied across thousands of codes.
2. **Order.** `provider_references` can legally come *after* `in_network`, so you can't resolve a reference until you've read the whole file.

I wanted two things from one pass over the file:

- **a certification report**, covering dangling references, NPIs that fail their check digit, negative rates, bad dates, unknown rate types, and conflicting prices for the same providers and terms;
- **an index** that answers "what does this plan pay NPI X for billing code Y?" fast.

I wrote a generator for synthetic files in the CMS schema shape. It reproduces both problems and can plant each kind of error, so every claim below is tested against known ground truth.

## First attempt

The obvious version is `json.load` the file, then scan it for each lookup. It's correct and simple, and I kept it as the reference validator. But Python objects are much bigger than JSON text: it peaked at **5.6× the file size**, 1.7 GB for a 300 MB file. A lookup walks every code: 3.9 ms at 300 MB, growing with the file.

The obvious fix for slow lookups is a dict keyed by `(npi, code)`. Lookups dropped to 2 µs, but the dict multiplies the repetition problem: every NPI in every group gets an entry for every code it appears under. On a 76 MB file it used **2.6 GB** and took 23 seconds to build. At 300 MB it ran out of memory. At 1.2 GB, so did plain `json.load`.

The textbook answer is an event-streaming parser such as ijson. Memory stays flat, but every token comes back to Python. With the backend available here it read **5 MB/s**, so a 1.2 GB file takes four minutes just to parse.

## The better design

**Parse the outside by hand, the inside in C.** I wrote a small walker that handles only the outermost object: keys, colons, commas and brackets. Each element of the two big arrays goes to `json.JSONDecoder.raw_decode`, which parses it at C speed. Memory is bounded by the largest single element plus a 1 MB buffer.

The hard part is the buffer edge. When a decode fails, is the element malformed, or does it just continue in the next read? My first rule said the same error twice, after reading more, means malformed. A Hypothesis property test, comparing the walker with `json.loads` for random JSON at random chunk sizes, broke that rule in seconds. A literal split across reads (`nu` | `ll`) gives the same error twice. Numbers have a sneakier version: `1.5e` | `300` decodes as `1.5` and stops at the `e`. The fix is a margin:

```python
if (err == last_err and len(self.buf) - e.pos >= _MARGIN   # 64 chars: longer than any literal
        and not e.msg.startswith(("Unterminated string", "number may continue"))):
    raise MalformedJSON(self.base + e.pos, e.msg)
```

**Validate in the same pass, with the same rules.** The streaming validator calls the same rule functions as the `json.load` reference, so the two can't drift. The tests require identical issue lists. Provider groups are interned by content, so each distinct group's NPIs are checked once, not on every inline copy. References used before they're defined go into compact arrays and get resolved after the last byte.

**Index into flat arrays.** Each negotiated price becomes one row of about 24 bytes in typed arrays. At the end, numpy builds compressed-sparse-row maps: NPI → groups → group sets, and billing code → a contiguous range of rows. A lookup is a binary search plus one vectorized membership test. The index saves as `.npy` files that a query process memory-maps instead of loading.

## Results

Each method ran in its own process with a 4 GB memory cap, and every method's answers to the same 1,000 lookups were compared:

| file | json.load + scan | json.load + dict | ratestream |
|---:|---|---|---|
| 76 MB | 451 MB, 785 µs | 2,614 MB, 2 µs | **82 MB**, 27 µs |
| 300 MB | 1,695 MB, 3.9 ms | out of memory | **193 MB**, 34 µs |
| 1.2 GB | out of memory | out of memory | **624 MB**, 34 µs |

At 1.2 GB, ratestream validated and indexed the file in 31 seconds and wrote a 103 MB index, about 9% of the file. On the parse layer alone it reads 150 MB/s at a flat 44 MB, 30× faster than ijson at the same memory. One caveat: at 1.2 GB nothing else could run, so that row's answers rely on the equivalence tests at smaller sizes.

The tests found two real bugs. One was the split-token bug above. The other appeared when I planted a "skip missing top-level fields" mutation and it survived. The test I wrote to catch it showed that an *empty* `in_network` array was being reported as missing. After the fixes, all 10 planted mutations are caught.

## Tradeoffs and what I'd do at scale

- **Build memory still grows.** Parsing is flat, but the index holds every price row: 624 MB for 1.2 GB, about half the file. I measured where it goes: row arrays, interning tables for distinct provider combinations, and numpy's sort copies. For files ten times bigger, I'd spill rows to disk in sorted runs and merge them (an external sort).
- **Python still touches each price.** About 120,000 rows a second, which is why the full build takes 31 s while parsing takes 8. A compiled per-row path would close most of that gap.
- **These checks are mine.** They're the things that obviously make a file "not accurate", not an official CMS validator.
- **At 100×:** `in_network` elements are independent. I'd record their byte offsets in a first pass, parse ranges in parallel, and resolve references in a final merge. Quarterly files mostly repeat, so hashing each element would let me re-check only what changed.

## What I'd do next

- An external sort for the row arrays, so build memory is bounded too.
- Parallel parsing by byte range.
- Parquet output, so analysts can query the rates with DuckDB.
- Running it against a real published payer file, to see how real redundancy compares with my generator's.

The code, benchmarks and a design doc covering the approaches I rejected are in the [repo](https://github.com/Anjali0777/ratestream).

Built with AI pair-programming (Claude); I reviewed the design, tests and results.
