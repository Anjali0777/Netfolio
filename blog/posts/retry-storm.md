---
title: Retry Storm
---

## What happened

Just after 7:00 BST on 20 October 2026, Google Cloud's europe-west2-b zone in London lost power. Banks, retailers, NHS England and the courts' video platform were among the services reported down. According to [Cloudswitched's write-up](https://www.cloudswitched.com/news/google-cloud-uk-outage-single-region-2026), mains power came back quickly but the backup generators didn't start. The other two London zones didn't fully absorb the load, and the power event was mitigated at 12:27. But most workloads weren't back until 14:48, and some were still impaired after 15:50. [The Register](https://www.theregister.com/paas-and-iaas/2026/10/20/google-cloud-says-a-power-event-caused-todays-outage/5304160) also covered the outage.

Restoring power didn't restore the services. I don't know what happened inside Google or its customers' systems, but "the cause is fixed and the system is still down" is a known pattern. It's called a **metastable failure**, and retries are its most common driver. I wanted to build the loop myself, watch it get stuck, and measure which fixes actually get it out.

## The engineering problem

Here's how the loop works:

1. Capacity drops. Queues grow, and response time climbs past the client's timeout.
2. Clients time out and retry. One user request now costs up to four attempts.
3. The server keeps working through attempts whose callers have already given up. That capacity is spent on nothing.
4. Capacity comes back, but demand is now about four times higher and the queue is full of dead work. Response time stays above the timeout, so the retries continue.

Nothing in that loop needs the original trigger to still be there.

I wrote a deterministic discrete-event simulator in Go to study it. A service has 100 workers, each taking 80 ms per request on average, which is 1,250 requests per second of capacity. Demand is 1,000 requests per second, so the service runs at 80% when healthy. For two minutes, a zone is lost and only 67 workers remain. Clients time out after one second. Every run is reproducible from a seed, which matters for an effect that depends on exact timing.

## First attempt

The baseline is what plenty of real clients ship with: three immediate retries, and a server with an unbounded first-in-first-out queue that works on everything it accepted.

The results over the 10-minute run:

- **It never recovers.** Goodput (requests that succeed in time) drops to zero during the outage and stays at zero for the remaining seven minutes after capacity is fully restored.
- **Clients send 3.67 attempts per request,** and 90.6% of the server's work goes to callers who have already given up.
- **Only 10.7% of requests are served** over the whole run. The queue reaches 1.5 million entries.
- **A short outage is enough.** I swept the outage length: a 5-second capacity loss recovers on its own, but **10 seconds is already enough** to tip it into a storm it never leaves, even with 20% headroom.

## The better design

The obvious fix is the usual advice: add exponential backoff with jitter. I tried that first.

**It changed nothing.** The results matched the naive run almost exactly: 10.7% served, never recovers, 3.67 attempts per request. Jitter fixes retries that are *synchronised*, where clients all retry at the same instant. Backoff spreads retries out over time. Neither reduces the *number* of retries, and this storm isn't a spike. It's a steady 3.7× load multiplier, held up by queueing delay longer than the timeout. Delaying a retry by up to two seconds doesn't help when the queue delay is minutes.

So I added the defences one at a time, and benchmarked each alone:

- **Retry budget (client):** a token bucket where retries can be at most 10% of new requests. This caps amplification at about 1.1×. It helped (47% served) but still took 204 seconds to recover, because the queue of dead work had to drain first.
- **Drop expired work (server):** don't start an attempt whose caller has already timed out. I expected this one to matter. **It didn't:** 11.2% served, never recovers. In a long FIFO queue, everything has expired by the time it reaches the front, so dropping the dead ones just moves the server on to the next doomed one.
- **Bounded queue (server):** cap the queue at 600 and reject new attempts at once when it's full. Alone, this fixed it: **96.4% served, recovering immediately.**
- **Adaptive LIFO (server):** when the queue is long, serve the newest attempts first, because those callers are still waiting. This also recovered, but wasted 15% of work and had a 3-second p99 latency.

The pattern was clear. What breaks the loop is **keeping queueing delay below the client timeout**. Then accepted work finishes before its caller gives up, and the retry multiplier disappears. The core check is small:

```go
if st.Server.QueueLimit > 0 && queue.Len() >= st.Server.QueueLimit && busy >= capacity {
    sec(e.t).Rejected++
    failed(e.t, a) // fast failure: the client learns at once
    continue
}
```

The tests check each guarantee directly:

- With drop-expired on, the server never starts an attempt after its deadline. The naive server does that more than 100,000 times.
- A retry is never taken with less than one token.
- The queue never passes its bound.

I verified the tests by planting bugs. **My first version of the tests missed two of the three,** and investigating why is how I found that dropping expired work does nothing on its own.

## Results

Here are the default runs: a 2-minute zone loss within a 10-minute run.

| Strategy | Requests served | Recovery after zone returns | Attempts per request | Wasted work | p99 latency |
|---|---:|---:|---:|---:|---:|
| Naive | 10.7% | never | 3.67 | 90.6% | 898 ms |
| Backoff + jitter | 10.7% | never | 3.67 | 90.6% | 898 ms |
| + Retry budget | 47.1% | 204 s | 1.05 | 55.3% | 821 ms |
| Server: drop expired only | 11.2% | never | 3.66 | 90.2% | 3,998 ms |
| Server: bounded queue only | 96.4% | 0 s | 1.11 | 0.5% | 931 ms |
| Server: all three | 96.6% | 2 s | 1.12 | 0.0% | 1,058 ms |
| **Layered (client + server)** | **96.7%** | **2 s** | **1.02** | **0.0%** | **571 ms** |

The results are consistent across five random seeds: naive never recovers, and the layered version is back within 0–7 seconds every time.

## Tradeoffs and what I'd do at scale

**I'd still layer both sides.** The server has to protect itself, because you never control every client, and the server defences alone already recover in 2 seconds with naive clients. A client retry budget is still worth having: it cuts amplification from 1.12 to 1.02 attempts per request, nearly halves p99 latency, and protects the *next* service in the chain, which might not have good defences.

The costs:

- **Fast rejection shows up as errors.** During the outage, the bounded queue rejects about 17% of attempts immediately instead of letting them wait. That's honest, since the capacity really isn't there, and an error lets clients fail over. But it looks worse on a dashboard than latency does.
- **The queue limit is a knob.** Too small and normal bursts get rejected; too large and you're queueing past the timeout again. A delay-based scheme like CoDel would target queueing time directly instead of length.
- **LIFO is unfair to the oldest requests.** That's fine with a bounded queue, where they'd time out anyway, but it starves them without one.

At scale, the danger grows with each layer of services. If three layers each retry three times, one user request can become 64 attempts at the bottom. Budgets at every hop, and retrying at only one layer, matter more than any single setting. When the zone comes back, traffic should ramp into it gradually so the backlog doesn't swamp it.

## What I'd do next

- **A chain of services** (edge → API → database) with retries at each layer, measuring how amplification compounds.
- **A circuit breaker with a half-open state,** plus a gradual traffic ramp when capacity returns.
- **A CoDel-style queueing-delay target** to replace the fixed queue limit.

The simulator, tests, benchmark and a design doc covering the approaches I considered are in the [repo](https://github.com/Anjali0777/retry-storm).

Built with AI pair-programming (Claude); I reviewed the design, tests and results.
