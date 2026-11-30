---
title: Exactly-Once Ledger
---

## What happened

On Monday 16 November 2026, thousands of US customers couldn't reach online banking or move money. Chase said it had "a temporary issue related to a software bug in an on-premise hardware system" and that "it is not cyber-related" ([Al Jazeera](https://aljazeera.com/news/2026/11/17/us-bank-outage-what-caused-chase-problems-and-zelle-payment-delays)). Customers of Bank of America, Wells Fargo and others reported problems too, because Chase was on the other side of their transfers. Some Zelle payments were delayed. Chase said transactions were posting normally again by about 6:30pm Eastern, but a restored system doesn't automatically mean every delayed payment has been completed.

I don't know anything about Chase's internals, and this isn't a reconstruction of them. What interested me is the problem every payments system is built around, which an incident like this brings into view. A server can die halfway through moving money. The client never gets an answer, so it sends the request again. What do the balances look like afterwards?

## The engineering problem

Two properties have to survive any crash at any moment:

1. **Conservation.** A transfer moves all of its amount or none of it. Money is never created or destroyed.
2. **Exactly-once effect.** However often a client retries, the transfer posts once. Anything the client was told "posted" must still be posted after a restart.

To test that, I needed crashes I could reproduce. I wrote a simulated disk where writes land in a buffer and only fsync makes them durable. A crash can be armed to fire on any write or fsync, before it runs. Power loss keeps the synced bytes plus a random prefix of the unsynced ones, so the log can end halfway through a record. On top of that I built a fuzzer that drives 200 transfers per seed. 5% of requests crash the process and 2% are delivered twice. On every crash, the client retries the same transfer. At the end it compares every balance against what the balances should be.

## First attempt

The baseline is what a lot of CRUD code does. Check the balance, write the sender's new balance, write the receiver's new balance, fsync, reply. Each balance is a JSON line, and on restart the last line for each account wins.

It fails in two separate ways, and I wrote a test for each before measuring anything:

- **The torn transfer.** If the process dies between the two writes, the debit survives and the credit doesn't. Money disappears. Two writes close together aren't atomic.
- **The double post.** If the reply is lost, the client retries, and the server has no idea it's a retry. It moves the money again.

Across 2,000 fuzz seeds, the naive ledger ended in the wrong state on **1,992**, and **1,220,581 cents** were created or destroyed along the way.

## The better design

**One record per transfer.** Each transfer becomes a single write-ahead-log record: key, from, to, amount and outcome. Balances are never stored. They are rebuilt by replaying the log. The debit and the credit are now one fact on disk, so a crash can't separate them.

**Framing with a checksum.** Every record is written as `[length][CRC-32][payload]`. On restart the ledger replays up to the first record that runs past the end of the file or fails its checksum, then stops. The CRC matters more than I expected. One test flips `"a":100` to `"a":900` inside a record. That's still valid JSON, and only the checksum catches it. The ledger also *truncates* the file at that point. Otherwise the next append lands after the garbage and is unreachable on the next restart. I tested the torn-tail logic at every possible byte cut point.

**Answer only after fsync.** The order is: stage the record, append, fsync, then apply it to in-memory balances and reply. A client told "posted" holds a durable fact. A client told nothing doesn't know, and idempotency keys exist for that case.

**Idempotency keys.** The client picks a key per transfer and reuses it on every retry. Replaying the log rebuilds the key table, and a known key gets its original answer back without writing anything. Two details took some thought. First, **rejections are logged too**. Otherwise a client gets "insufficient funds", a deposit arrives, the client retries, and money it was told wouldn't move moves anyway. Second, a key reused with a different amount returns `key_conflict` instead of silently replaying the old answer.

**Group commit.** fsync costs about 0.1 ms on this disk and dominates everything else. Transfers that arrive in the same event-loop turn are staged together and share one write and one fsync. The balance check counts the pending debits of earlier transfers in the batch. Without that, five concurrent 100-cent transfers from a 250-cent account would all pass. There's a test for exactly that case.

**The test suite found a bug I hadn't thought about.** My first group-commit version retried the flush after a failed fsync and then told the client "posted". That's the PostgreSQL "fsyncgate" lesson: after an fsync error, the kernel may have dropped the data, and a second fsync can report success anyway. Now a failed write or fsync rejects every waiter in the batch, and the ledger refuses work until it's reopened. Reopening replays only what actually reached the disk.

I also planted seven bugs in the ledger to check that the tests notice:

- skip the CRC check
- skip the key lookup
- apply before fsync
- skip the truncate
- don't log rejections
- ignore pending debits
- retry after a failed fsync

Six were caught right away. "Apply before fsync" survived, because every test rebuilt the ledger after a crash and never looked at in-memory state. I added an assertion that readers never see money move that didn't reach disk. All seven are now caught.

## Results

| ledger | seeds ending wrong (of 2,000) | money created/destroyed |
|---|---:|---:|
| naive | 1,992 | 1,220,581 ¢ |
| WAL, keys ignored | 1,972 | 0 |
| WAL + idempotency keys | **0** | **0** |

The middle row is an ablation. With atomic records alone, money is conserved, but retries still double-post. Each mechanism fixes a different failure, and you need both.

On real files with fsync, a single client does about 6,200 transfers a second whichever design you use. It's fsync-bound either way, so correctness costs nothing at one client. With group commit, 8 clients reach about 36,000 transfers a second at 0.125 fsyncs per transfer. 256 clients reach 170,000–201,000 at 0.004, with p99 latency of 7–8 ms. I give ranges because throughput moved by up to 30% between runs on this shared VM.

## Tradeoffs and what I'd do at scale

- **Recovery time grows with history.** Replaying a million records (77 MB) takes 1.9 seconds. The standard fix is checkpoints: snapshot balances and keys at a log offset, then start a new segment.
- **The key table grows forever.** A million keys use about 260 MB of heap. Real APIs expire keys after a window (Stripe uses 24 hours), and that window becomes part of the contract with clients.
- **It's one node.** To survive losing the machine itself, the log must be replicated to a quorum before acknowledging. One fsync becomes a network round-trip, which makes batching matter even more.
- **The flush policy is naive.** Flushing once per event-loop turn is simple. Production would cap batch size and wait time, so one burst can't stretch p99.

## What I'd do next

- Checkpointing with log segment rotation, plus a test that crashes *during* a checkpoint.
- Key expiry with an explicit "too old to retry" response.
- A binary record format to roughly halve log size and replay time.
- Running the fuzzer against a real filesystem through a fault-injecting layer, to check the simulated disk isn't kinder than the real one.

The ledger, the fuzzer, the benchmark and a design doc are in the [repo](https://github.com/Anjali0777/exactly-once-ledger).

Built with AI pair-programming (Claude); I reviewed the design, tests and results.
