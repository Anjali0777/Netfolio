---
title: Tailswap
---

## What happened

On 22 November 2026, Delta's automated weight-and-balance system failed. Crews switched to manual procedures, departures bound for Atlanta paused for about an hour, and more than 1,000 flights were delayed. On 3 December, a second, shorter IT outage delayed early-morning departures in Atlanta and Los Angeles ([AirHelp](https://www.airhelp.com/en/flight-disruptions/delta-it-outage-flight-delays-atlanta-los-angeles-04122026/)). Both came after the 14 November nationwide ground stop ([CS Monitor](https://www.csmonitor.com/Business/2026/1115/us-air-travel-resumes-faa)).

I don't know how Delta re-plans its day, and this isn't a model of its systems. What caught my attention is the moment *after* the outage. The system is back, but aircraft are in the wrong places at the wrong times, and every decision for the rest of the day is now an optimization problem.

## The engineering problem

Once departures resume, an operations center has to decide which aircraft flies which flight, at what time, and which flights to cancel. Two goals:

- passengers lose as little time as possible, and
- every airport still has the aircraft it needs for tomorrow's first wave.

I modelled a single fleet (aircraft are interchangeable) and these rules:

- A flight can leave at its scheduled time plus a delay from a fixed grid, or be cancelled.
- An aircraft can only depart from where it is, 40 minutes after landing.
- A closure stops departures at an airport for a window.

Costs are rules of thumb and adjustable: $1 per passenger-minute of delay, $250 per cancelled passenger, and $25,000 for each aircraft missing from where tomorrow needs it. The test days are synthetic: two hub-and-spoke networks with 25 to 100 aircraft. One scenario is a 3-hour departure stop at one hub; the other is a 90-minute nationwide stop.

The hard part is that every decision ripples. Delaying one flight delays that aircraft's next four. Swapping two aircraft fixes one flight and can break another three hours later. And sometimes cancelling a single round trip is the cheapest way to stop a cascade.

I wrote one validator first. It checks that a plan is physically executable and scores it, and every method and every test goes through it.

## First attempt

The baseline is doing nothing clever. Every aircraft keeps its planned rotation, and each flight leaves at the first allowed slot once its aircraft is ready, so delay rolls down the rest of the day.

Then I wrote the obvious improvement, a greedy dispatcher. Take flights in scheduled order and give each one whichever aircraft at that airport can fly it soonest. It runs in under a millisecond and cuts cost by 17–23% compared with the cascade.

But it's myopic in two specific ways. It never cancels a flight on purpose, and it doesn't know whether the aircraft it grabs will be needed somewhere else later. It actually leaves *more* flights 15+ minutes late than doing nothing, because it spreads delay around instead of containing it.

## The better design

The core is a **time-space network**:

- Nodes are (airport, time) events.
- Ground arcs chain each airport's events in time; following one means an aircraft is waiting.
- Every allowed (flight, delay) pair becomes its own arc, from the departure event to the moment the aircraft is ready again at the destination.

One unit of flow is one aircraft's day, so "you can only depart from where you are, once you're ready" is just flow conservation. Cancelling is the default, so each flight arc's cost is its delay cost minus what cancelling would have cost. A min-cost flow solver then finds the best day.

Except for one constraint a flow can't express: **each flight is flown at most once**. Nothing stops two aircraft from both taking different delay options of the same flight. That's the hard core of the problem, so I handled it with Lagrangian relaxation. Each flight gets a penalty λ that it pays every time it's flown:

```go
// x[f] = how many times flight f was flown in the relaxed solution
dir[f] = float64(x[f]-1) + 0.7*dir[f]          // deflected subgradient
lambda[f] = max(0, lambda[f] + step*dir[f])
```

Flown twice, its penalty goes up. Never flown, its penalty comes down. Each relaxed solve gives a **proven lower bound**: no plan on this delay grid can cost less. A repair step bans the duplicates and re-solves, which produces an executable plan. The gap between the two numbers says how far from optimal the plan can be. I report that gap with every result.

Getting there took several wrong turns, and the tests caught two real bugs along the way:

- **A stop condition that quit after one iteration.** It compared infinity with infinity whenever no plan existed yet.
- **A sequential heuristic that made things worse.** It routed aircraft one at a time along their best path, and came out 62% worse than greedy, because early aircraft grabbed flights that later ones needed more. The validator also caught it producing a plan where one aircraft flew the same flight twice.
- **Deflection made convergence much faster.** Mixing in the previous direction cut the gap at 60 iterations from 19.7% to 3.1%.
- **Warm starts were 5× faster but had a bug.** I re-optimized from the previous flow instead of solving from zero each iteration: 22.7 s down to 4.5 s at 50 aircraft. A property test comparing warm and cold solves under random changes found that nodes unreachable at the first solve kept an infinite potential, so arcs unbanned later were never priced.

## Results

Means over 5 seeded days, all plans checked by the same validator:

| scenario | aircraft | vs greedy | proven gap | time |
|---|---:|---:|---:|---:|
| hub outage, 3 h | 25 | −12.3% (5/5 days) | 0.2% | 0.7 s |
| hub outage, 3 h | 50 | −12.8% (5/5) | 1.1% | 4.8 s |
| hub outage, 3 h | 100 | −7.8% (4/5) | 9.2% | 41 s |
| national stop, 90 min | 25 | −9.0% (5/5) | 0.4% | 0.8 s |
| national stop, 90 min | 50 | −7.9% (4/5) | 4.4% | 4.4 s |
| national stop, 90 min | 100 | −2.3% (2/5) | 7.7% | 38 s |

The interesting part is *how* it wins. The optimizer cancels 2–9 flights a day on purpose. In exchange, passenger-delay minutes drop by 28–47% compared with greedy, and flights 15+ minutes late drop by 30–45%. No plan left an aircraft out of position for tomorrow. On 40 tiny instances small enough to brute-force, the lower bound never exceeded the true optimum, and the optimizer found the exact optimum on 38.

The honest limit: at 100 aircraft the subgradient hasn't converged within 150 iterations, and on the nationwide stop it only beat greedy on 2 of 5 days.

## Tradeoffs and what I'd do at scale

- **The cost weights decide the plan.** Saying one cancelled passenger equals 250 minutes of delay is a judgment call. Change it, and the optimizer cancels more or less.
- **The delay grid is a discretization.** The bound is exact on the grid, not beyond it.
- **No crew, one fleet.** Real recovery has fleet types, crew duty limits and maintenance. Crew is often the binding constraint.
- **Scaling.** A real airline has thousands of flights a day. I'd decompose by fleet and by a recovery window, freezing aircraft the disruption can't reach. I'd also replace plain subgradient with column generation over aircraft routes on a real LP solver, which is the industrial approach.
- **Production fallback.** I'd always return the cheaper of the optimizer's plan and greedy's. Greedy costs under a millisecond, and the 100-aircraft results show it can still win.

## What I'd do next

- A rolling horizon: re-plan every 15 minutes as delays become known, warm-starting from the last plan.
- A bundle method for the duals, to fix convergence past 100 aircraft.
- Crew legality as a coupled second stage.
- Validate against a real published schedule instead of synthetic days.

The solver, baselines, benchmark and a design doc covering the approaches I rejected are in the [repo](https://github.com/Anjali0777/tailswap).

Built with AI pair-programming (Claude); I reviewed the design, tests and results.
