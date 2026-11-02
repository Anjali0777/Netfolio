---
title: Gapfill
---

## What happened

On 15 October 2026, Nasdaq reported a network disruption at its facility in Carteret, New Jersey. According to [Reuters](https://www.investing.com/news/stock-market-news/nasdaq-reports-network-disruption-us-equities-data-feeds-impacted-4952331), it caused intermittent data gaps across all of its US equities markets. [Financial News](https://www.financial-news.co.uk/nasdaq-network-disruption-hits-us-equities-data-feeds/) reported that Nasdaq, Nasdaq Texas and Nasdaq PSX were all affected, and that Nasdaq pointed clients to its Chicago feeds as a backup. [GuruFocus](https://www.gurufocus.com/news/9126324/nasdaq-resolves-network-data-interruptions-impacting-us-equities-markets-ndaq) reported it resolved at about 2:25 PM ET, roughly three hours later, with Nasdaq asking anyone who had lost data to submit recovery requests.

That last part interested me most. Every trading system on the receiving end had to answer the same question: my copy of the order book has holes in it, so how do I get back to the truth quickly, without hammering a recovery service that every other firm is hitting at the same moment?

## The engineering problem

Exchange feeds like Nasdaq's ITCH send every order event as a numbered message: an order added, partly cancelled, executed or deleted. Messages travel in UDP multicast packets. A consumer rebuilds the book by applying them, and the result is only right if **every message is applied exactly once, in order**. Miss a single cancel and your book shows shares that aren't really there.

UDP drops packets, duplicates them and delivers them out of order. During an incident it can go quiet for seconds. A consumer has to:

- **Notice gaps from the sequence numbers.** That includes gaps at the very end of the feed, where no later packet arrives to reveal them.
- **Tell late packets apart from lost ones,** so a packet that's merely late doesn't trigger a pointless retransmission.
- **Fetch only what's missing** from a shared, bandwidth-limited recovery server.
- **Get back to a correct, current book** as fast as possible.

I built a simulator to test this:

- an exchange that generates realistic order flow and keeps a full message log plus a snapshot of the book every 5,000 messages
- a network that can drop, duplicate or reorder packets, or black out completely
- a recovery server with a fixed bandwidth, shared between retransmitted messages and snapshots

## First attempt

The simplest correct strategy: on any gap, throw the book away and replay the whole day from message 1. Live packets that arrive during the replay are buffered and applied once it catches up.

It sounds wasteful, but it isn't crazy. It's the one recovery path that can't leave you with a slightly wrong book, because nothing from the broken state survives.

Before I measured anything, my property test found a bug in it. The test runs random combinations of packet drops, duplicates, reordering, blackouts and bandwidth, and checks the book is exactly right at the end. It failed when the last packets of a session were lost. My consumer only looked for holes between messages it had already received, so a gap at the tail, with nothing after it, was invisible. Real feeds solve this with heartbeats that carry the latest sequence number, so I added them to the simulator and to the consumer.

Then I measured it. The session was 600,000 messages, with a 30,000-message blackout mid-session plus 0.1% random packet loss:

- The final book was correct, but full replay **fetched 2.2 million messages** from the recovery server, almost 4× the day's volume.
- It was in sync with the live feed only **10.8%** of the time.
- It took **959 ticks** to recover after the blackout.

With just steady 0.1% packet loss and no blackout, it was in sync **8%** of the time. Each rebuild takes long enough that another packet is lost before it finishes, so it never catches up.

## The better design

The fix has three parts.

**1. Fetch only the holes.** Missing sequence numbers come in runs: a lost packet is 20 consecutive messages, a blackout is 30,000. So I store holes as merged ranges in an interval set rather than as individual numbers, and the bookkeeping grows with the number of gaps, not the number of lost messages. A reorder buffer holds messages that arrive ahead of a hole and applies them the moment the hole fills.

**2. Don't mistake a late packet for a lost one.** A hole is only requested if it's still open one tick after it appeared. Adjacent holes are merged into one request, and a range that's already been requested is never asked for again while it's in flight.

**3. Switch to a snapshot when that's cheaper.** If the missing ranges add up to more than about 1.5× the size of the book, ask for the exchange's latest snapshot instead, restore from it, and fill only the short stretch after it. A blackout then costs roughly the book's size, about 4,500 resting orders, rather than every message that was missed.

The core decision is small:

```python
if todo.total() > self.snapshot_factor * max(len(self.book), 1):
    self.snapshot_pending = True
    return [("snapshot",)]
```

The tricky part is proving it's correct, because a snapshot means the consumer deliberately skips messages. So the property test records every sequence number the consumer applies. It requires that the record runs strictly 1, 2, 3 … to the end, with only two kinds of jump allowed:

- back to 1 when the baseline resets
- from S to S+1 right after a snapshot taken at S

To check the tests can actually catch bugs, I planted an off-by-one in snapshot restore and another in the interval merging. Both were caught.

## Results

The same 600,000-message session, with a 30,000-message blackout plus 0.1% packet loss:

| Strategy | Book exact at end | Recovery messages fetched | Time in sync | Ticks to recover | p99 staleness (msgs) |
|---|---|---:|---:|---:|---:|
| Full replay | yes | 2,232,720 | 10.8% | 959 | 446,500 |
| Range gap-fill | yes | 30,500 | 96.2% | 21 | 19,500 |
| **Gap-fill + snapshot** | yes | **4,962** | **97.7%** | **3** | **380** |

With steady packet loss and no blackout:

| Loss rate | Full replay: time in sync | Gap-fill: time in sync | Gap-fill: messages fetched |
|---|---:|---:|---:|
| 0.05% | 12.0% | 98.9% | 260 |
| 0.1% | 8.1% | 96.8% | 800 |
| 1% | 0.9% | 76.5% | 6,440 |

What the numbers show:

- **Every strategy ends with an exact book.** Correctness was never the difference; the cost of reaching it was.
- **Targeted gap-fill cuts recovery traffic** from millions of messages to hundreds or thousands.
- **The snapshot is what makes the blackout cheap:** back in sync in 3 ticks instead of 21.

## Tradeoffs and what I'd do at scale

At 1% packet loss, gap-fill is only in sync 76.5% of the time. That's the price of the one-tick grace period: every lost packet costs at least one stale tick before it's requested. Without the grace period, every late packet would trigger a retransmission. Real systems tune this per feed, usually in microseconds, based on how much reordering that network actually shows.

The snapshot path gives up one thing the baseline has: it trusts the exchange's snapshot to match the message stream. Replaying from message 1 never has to trust anything. That's the honest reason some firms keep full replay as a last resort, even though it's too slow for live recovery.

At scale:

- **Two feeds come first.** Exchanges publish every feed twice over separate network paths, and consumers take whichever copy arrives first, so most random loss never reaches this layer. Recovery like this handles what both copies lose, as when Nasdaq's disruption hit all three of its markets at once.
- **Python is the speed limit.** It processes a message in about 4 µs here. A C++ or Rust version with pre-allocated buffers and orders stored in an array indexed by ID would handle tens of millions a second. The gap tracking would barely register, because it grows with the number of gaps, not messages.
- **When every client asks at once,** the recovery server needs admission control, and clients should add random jitter to their requests. Preferring snapshots for big gaps already reduces how much each client needs.

## What I'd do next

- **Model the two redundant feeds** in front of the recovery layer, and measure how much loss actually gets through.
- **Learn the network's typical reorder delay** and wait just that long before requesting a hole, instead of a fixed tick.
- **Port the hot path to Rust:** applying messages and the reorder buffer. Then benchmark messages per second.

The code, tests, benchmark and a design doc covering the rejected approaches are in the [repo](https://github.com/Anjali0777/gapfill).

Built with AI pair-programming (Claude); I reviewed the design, tests and results.
