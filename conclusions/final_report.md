# CVRPTW with a Heterogeneous Fleet — Final Benchmark Report

Greater Santiago synthetic instances · Clarke-Wright vs Clarke-Wright + local search vs OR-Tools vs Hexaly

Run of 2026-12-03 · report version 1.0

## 1. Purpose and scope

This report documents, end to end, a benchmark of four methods for the Capacitated Vehicle
Routing Problem with Time Windows and a heterogeneous fleet (CVRPTW-HF): how the test
instances were generated, how each method was modelled and run, how the run was executed and
validated, what the numbers say and what we conclude from them.

The question behind the benchmark is practical: for a routing consultancy, is a commercial
local-search solver (Hexaly) worth licensing against a free library (Google OR-Tools Routing)
and against what a senior OR engineer can build in about a week (a Clarke-Wright savings
heuristic with a local search)? The comparison is deliberately fair rather than tuned: one
shared cost model, one independent validator, the same wall-clock limit for every method, one
thread each, and every result re-evaluated from the visiting orders alone.

The code, the instances and this report live in the `cvrptw-bench` repository (Python 3.11,
MIT). Everything below is reproducible with the commands in Appendix A.

## 2. The problem

A single distribution centre in Greater Santiago serves *n* customers in one working day
(10:00–18:00). Each customer has a load (one dimension, "units" ≈ kg), a service time that grows
with the load, and a hard delivery time window. The fleet has three vehicle types (small,
medium, large) with different capacities, counts, fixed costs per vehicle used and costs per
kilometre. A vehicle makes at most one trip, may leave the depot late, may arrive early and wait
for free, and must be back before closing.

Travel is on a synthetic network: Haversine distance × 1.3 detour factor at a constant 30 km/h.

The solver decides *which* customers are served (the instance may be over-subscribed by
design), *which* vehicle serves each, *in what order*, and *when* (implied by the sequence).

**Objective, lexicographic:** (1) maximise the number of customers served; (2) among plans with
equal coverage, minimise total cost = Σ fixed cost of the vehicles used + Σ cost per km × route
distance. Capacity, time windows, horizon and one-trip-per-vehicle are hard; a plan that breaks
any of them is *invalid* and reported as such. Unserved customers are not a violation; they are
reported with a diagnostic reason.

## 3. Instance generation

### 3.1 Design factors and naming

The set is a full factorial of four factors, 4 × 3 × 3 × 3 = **108 instances**:

| Factor | Levels | Notes |
|---|---|---|
| Size *n* | 100, 200, 400, 600 | customers |
| Spatial family | R, C, RC | R uniform; C clustered (k ≈ n/40 clusters, Gaussian σ ≈ 1.2 km); RC half clustered, half uniform |
| Time-window profile | L, M, T | shares of wide / medium / tight windows: L = 70/20/10 %, M = 33/33/34 %, T = 10/20/70 % |
| Capacity stress | 60, 85, 105 % | total demand ÷ fleet capacity; the fleet is sized to hit the target |

An instance is named `{family}-{n}-{profile}-{stress}`, e.g. `RC-400-T-105`. Its random seed is
`sha256(global_seed, name)` with `global_seed = 42`, so any instance is regenerated bit-for-bit
on its own and the set is stable if instances are added. `bench generate` writes the 108
instances, their seed solutions and an `index.csv` with the factors and statistics of each one
in about two seconds.

### 3.2 Geography

Depot and customers are sampled by rejection inside a hand-digitised polygon (~790 km²) of the
consolidated urban area of Greater Santiago, traced along the 2017 census urban limit
(`santiago_urban.geojson`, packaged with the code). It keeps Quilicura, Huechuraba, La Dehesa,
Las Condes, Peñalolén, La Florida, Puente Alto, San Bernardo, Maipú and Pudahuel and leaves out
the airport, the foothills and the rural fringe. Cluster seeds are sampled the same way, and
cluster points that fall outside the polygon are re-sampled. The depot is uniform inside the
polygon, one per instance; its distance to the customers' centroid is stored in the metadata,
because an edge depot makes an instance markedly harder than a central one.

### 3.3 Demand, service time and fleet

| Parameter | Value |
|---|---|
| Small orders | 90 % of customers, U[10, 60] units |
| Large orders | 10 % of customers, U[200, 1 000] units — never fit the small vehicle, always fit the large |
| Service time | 180 s + 3 s per unit (≈ 5 min small, 13–53 min large) |
| Vehicle types (capacity) | small 800 / medium 1 600 / large 3 200 units |
| Fixed cost per vehicle used | 20 000 / 30 000 / 45 000 CLP |
| Cost per km | 350 / 500 / 700 CLP |
| Fleet mix | blocks of 3 : 2 : 1 (small : medium : large), one block = 6 vehicles, 8 800 units |

Fleet sizing: demands are sampled first; the capacity target is Σ demand ÷ stress; candidate
fleets are *b* full blocks plus at most one partial block, always with at least one large
vehicle. For stress ≤ 100 % the candidate closest to the target among those with capacity ≥
demand is taken; for 105 % the closest among those with capacity < demand, so an over-subscribed
cell really is over-subscribed even at *n* = 100 where a five-vehicle fleet is coarse. The
achieved ratio is stored (0.59–0.61, 0.82–0.86 and 1.01–1.07 across the set).

### 3.4 Time windows built around a seed solution

Windows are not drawn blindly; they are centred on the arrival times of a *seed solution* built
on the real fleet, so that no customer is unreachable by construction and a feasible plan of
known coverage exists for every instance:

1. **Seed routes.** Customers are swept by angle around the depot from a random start; vehicles
   are taken in repeating blocks mirroring the fleet mix, smallest type first inside each block;
   each vehicle takes consecutive customers while capacity and a route-duration cap (horizon
   minus a 10 % margin) hold; each route is re-ordered by nearest neighbour + 2-opt. Deferred and
   leftover customers go to the cheapest feasible insertion in a real route, else to a route on
   an unused real vehicle, else to *virtual* large vehicles that exist only to place windows.
2. **Spread.** Each seed route gets a random departure offset within its slack, so windows
   cover the whole day instead of clustering at 10:00.
3. **Width and centre.** Each customer draws a window class from the profile — wide U[4 h, 8 h],
   medium U[1.5 h, 3 h], tight U[30 min, 60 min] — centred on the seed arrival with a ±10 %
   jitter, clipped to the horizon, shifted so the seed arrival stays inside and
   `e_i + s_i + t_i0 ≤ closing` holds, and rounded outwards to whole minutes.
4. **Repair.** With the windows in place, the virtual customers are tried once more into real
   routes against the actual windows.

Consequences, measured on the set: at 60 % stress the seed serves everyone, so a full-coverage
solution is known to exist; at 85 % it leaves at most 0.5 % of customers; at 105 % the leftovers
(1–20 %, capacity-bound) are over-subscription by design. Tight profiles can still make an
instance time-infeasible for the solvers — that is the intended experiment, and a second stress
measure, `time_stress_est` (busy time of the seed routes ÷ fleet-hours), is stored because with
tight windows the binding resource is often time, not capacity.

The seed solution is written next to each instance (`<name>.seed.json`), validated by the
independent validator and shown as a baseline row in the report. Solvers never read it.

### 3.5 Shared core: one cost model, one judge

`core/matrices.py` computes, once per instance, integer matrices of distance (m), travel time (s)
and per-type arc cost (CLP). Every solver, the validator and the plots use these integers;
nobody recomputes distances. A solver returns only a plan (vehicle → ordered customers);
`bench validate` recomputes schedules, loads, distances and costs from the visiting orders,
lists every violation (capacity, time window, horizon, unknown vehicle or customer, duplicate
customer), reports discrepancies between the stored and recomputed numbers, and classifies each
unserved customer (`insertable`, `capacity`, `time_window`, `unreachable_window`, `oversized`).
Its verdict — not the solver's own report — is what every table below shows.

## 4. The algorithms

### 4.1 `cw` — Clarke-Wright savings for time windows and a limited heterogeneous fleet

Own implementation (`solvers/clarke_wright.py`). Start with one route per customer. For every
pair (i, j) with j among the 30 nearest neighbours of i, the saving of driving i → j instead of
returning to the depot is `s_ij = d_0i + d_j0 − λ·d_ij` (direction-specific, since time windows
make the problem asymmetric). Pairs are taken from the largest saving down, and two routes are
joined when the joined load fits *some* vehicle type and every stop stays inside its window —
an O(1) check from the earliest departure at i and the latest feasible start at j, kept in
per-route forward and backward arrays.

Two things differ from the textbook. While there are more routes than vehicles every feasible
merge is taken, even at a negative saving (coverage first); once routes ≤ vehicles a merge must
lower the real cost with the types the loads imply (fixed + per km), so distance savings cannot
push two cheap vans into one expensive truck. Vehicle types and availability are settled after
merging: each route takes the smallest available type that fits (largest routes first); routes
left without a vehicle are dismantled and their customers re-inserted at the cheapest feasible
place — in a route, in a route upgraded to a bigger spare vehicle, or alone on a spare vehicle;
whatever still does not fit is reported unserved with its reason.

Multi-start: run 0 is the deterministic classic (λ = 1); the next 19 draw λ ∈ [0.6, 1.4] and
perturb each saving by ±10 %. The best plan by (served, −cost) wins; the winning (λ, seed) is
recorded so it can be replayed. `cw` stops after its 20 starts, usually in about a second, and
reports its shorter wall time.

Known limitation, stated on purpose: savings are distance-based, so the type-dependent cost is
only felt at type assignment; a cost-aware saving (Golden et al.) would reject some merges that
`cw` accepts. The local search corrects most of it. Multi-start `cw` is a constructive with
restarts, not a metaheuristic — the question is what a solid week of engineering buys, not
whether an ALNS can beat Hexaly.

### 4.2 `cw_ls` — the same, followed by a variable-neighbourhood descent

`solvers/local_search.py` continues from the `cw` starts: relocate, swap, 2-opt*, or-opt (chains
of 2–3), intra-route 2-opt, route split (two halves on cheaper vehicles), route elimination,
vehicle re-typing, and after every descent an insertion pass for the unserved customers
(direct, by upgrading a vehicle, on a spare vehicle, or by ejecting a neighbour that fits
elsewhere). Moves are restricted to the 30 nearest neighbours; inter-route feasibility is O(1)
from the per-route arrays; first improvement; strict lexicographic acceptance (served, then
cost). One descent converges in 1–25 s on this set and cuts the `cw` cost by 5–25 %. The rest of
the common time limit is spent the simple way: the descent is run again from the next-best
`cw` starts (fresh ones are built when the 20 are exhausted) and the best final plan is kept,
which on the tight instances recovers the last one or two customers.

### 4.3 `ortools` — Google OR-Tools Routing

`solvers/ortools_solver.py` builds the Routing model on the shared integer matrices: one cost
matrix per vehicle type registered in C++ (`RegisterTransitMatrix`, no Python callbacks in the
search) and assigned per vehicle; `SetFixedCostOfVehicle` so the fixed cost is charged only when
a vehicle is used; a capacity dimension with per-vehicle capacities; and a time dimension whose
cumul is the service start (transit = service at origin + travel, unbounded slack = waiting,
customer cumuls inside their windows, vehicle start and end inside the horizon, free departure).
Every customer is optional through a disjunction with one uniform penalty larger than any
achievable routing cost, which makes OR-Tools' single objective exactly the benchmark's
lexicographic one. This is checked, not assumed: the tests assert that OR-Tools' objective
equals the validator's cost plus penalty × dropped on every run. Search: `PATH_CHEAPEST_ARC`
first solution + `GUIDED_LOCAL_SEARCH`, single-threaded, with the common time limit; an
at-solution callback records every improvement for the time-to-best and the convergence trace.

### 4.4 `hexaly` — Hexaly Optimizer 15, list-variable model

`solvers/hexaly_solver.py` follows the list-variable idiom of Hexaly's own CVRPTW template, on
the shared integer matrices. One list variable per vehicle (the fleet expanded to individual
vehicles); per vehicle, the load (a `sum` over the list) must fit its capacity, the service
starts are a recursive `array` — `start_0 = max(e, opening + travel)`,
`start_i = max(e_i, start_{i−1} + service + travel)`, i.e. free departure and free waiting —
and the route cost is the fixed cost if the list is not empty plus the arc costs read from the
matrix of the vehicle's type.

Two modelling choices were made on data (both documented in the repository, with the earlier
runs behind them):

* **Time windows, soft.** As in Hexaly's template, total lateness is a first-priority objective
  driven to zero (`time_windows: soft`, the default; it keeps the search space connected) rather
  than a set of constraints (`hard`). The validator accepts zero lateness only; a run whose final
  lateness is not zero is reported as an error, never as a result. On three instances at the
  common limits, soft won on all three under the coverage-first objective.
* **Optional customers, dummy list.** The template's idiom is one list per vehicle and
  `disjoint` over them (a customer may be in no list). The published formulation instead uses a
  `partition` of the vehicle lists plus one extra uncosted, unconstrained list that collects the
  unserved customers (`unserved: dummy_list`). Same feasible set and objective, but Hexaly 15
  maintains the partition form about 2.8× faster (iterations per second) and, measured, only
  parallelises partition models — a `disjoint` model stays on one core whatever `nb_threads`
  says. On all 108 instances at one thread it was cheaper on 54 and dearer on 36 at equal
  coverage (−1.1 % on average), so it is the default.

Objectives in lexicographic order: minimise lateness, maximise customers served, minimise total
cost. `nb_threads = 1`, the config seed and the common time limit (model build time counts
against it, as for OR-Tools); a `TIME_TICKED` callback records every improvement for the
time-to-best and the convergence trace, and the final (served, cost) Hexaly reports is asserted
equal to the validator's in the tests.

Modelling effort, as a proxy (code lines without comments): the Hexaly model is 69 lines and its
adapter 145; the OR-Tools model 42 and its adapter 109; the own heuristic about 890.

### 4.5 What is common to all four

| Item | Setting |
|---|---|
| Wall-clock cap per instance | 60 s (*n* ≤ 200), 120 s (*n* = 400), 180 s (*n* = 600) — the same cap for every solver |
| Threads | 1 per job (Hexaly `nb_threads = 1`; OR-Tools local search is single-threaded) |
| Seed | 42 |
| Input | the same integer matrices; solvers never read the seed solution |
| Output | a plan only; re-evaluated by the validator; `status: error` rows for failures, never silent gaps |
| Time-to-best | recorded from each solver's own improvement callback |

## 5. Execution report

| Item | Value |
|---|---|
| Date | 2026-12-03 (instances generated 08:53 local; run 08:56 → 10:29 local, UTC−3) |
| Machine | Apple M4 Pro (10 performance + 4 efficiency cores), 24 GB, macOS 27.2.1 |
| Software | Python 3.11.18, OR-Tools 9.15.6755, Hexaly 15.0.20260812 (evaluation license), numpy 2.4.4, pandas 3.0.2, `cvrptw-bench` 0.1.0 |
| Command | `bench run --out results/final --solvers cw,cw_ls,ortools,hexaly --workers N --no-plots` under `caffeinate -i` |
| Limits | 60 s (*n* ≤ 200), 120 s (*n* = 400), 180 s (*n* = 600); one thread per job; seed 42 |
| Jobs | 108 instances × 4 solvers = 432; 0 errors; 432 / 432 valid by the independent validator |
| Wall time | 93 min in two segments (see below); ≈ 9.5 h of single-core solver time |
| Report | `bench report results/final --gallery 3 --basemap esri-gray` → `report.html` (14.1 MB) + `tables/*.csv` in 22 s |

**Parallelism, and one deviation from a homogeneous run.** The run started with 4 workers
(run-level CPU probe: 4.01 effective cores, no slowdown). At 204 / 432 jobs — all of *n* = 100
and most of *n* = 200 — the user asked for 8 workers; the run was stopped, its orphaned worker
processes were terminated by PID, and the same command was resumed with `--workers 8`
(`bench run` skips every job that already has a `solution.json`, so the jobs in flight at the
stop were simply redone). The second segment's probe measured 7.24 effective cores (slowdown
1.1 with 8 concurrent jobs, the machine also carrying other work), i.e. each job still had
essentially a full core. The run metadata records both segments (`started`, `resumed`,
`cpu_probe`). Because every solver is single-threaded and capped by wall clock, the change of
parallelism affects at most the small share of CPU each job lost to contention in the second
segment; it does not change the limits or the footing between solvers.

**Validation.** Every `solution.json` was re-evaluated from its visiting orders by
`bench validate` logic at write time (`validation.valid`), and again by `bench report` when
collecting the tables: 432 / 432 valid, 0 `status: error` rows. Hexaly's soft time-window
formulation ended with zero lateness on every instance (a non-zero final lateness is reported as
an error, never as a result).

**Artefacts.** `results/final/<instance>/<solver>/solution.json` (plan, metrics, validation,
convergence trace), `results/final/log.jsonl` (one line per job), `results/final/run_meta.json`
(config, host, probes), `results/final/report.html` and `results/final/tables/` (`overall`,
`by_n`, `by_family`, `by_tw_profile`, `by_capacity_stress`, `results_by_instance`,
`results_long`). Plots were skipped during the run (`--no-plots`); the report's gallery drew
three instances afterwards.

## 6. Results

### 6.1 Overall

| Solver | Instances at best coverage | Customers missed (sum) | Best cost (wins) | Mean cost gap | Median | Worst | Mean time to best |
|---|---|---|---|---|---|---|---|
| OR-Tools | 108 / 108 | 0 | 58 | 1.0 % | 0.0 % | 9.3 % | 81 s |
| Hexaly (1 thread) | 80 / 108 | 42 | 39 | 1.7 % | 0.2 % | 15.3 % | 84 s |
| CW + local search | 89 / 108 | 22 | 11 | 3.3 % | 3.1 % | 10.4 % | 48 s |
| Clarke-Wright | 80 / 108 | 73 | 0 | 20.9 % | 20.0 % | 53.6 % | 0.1 s (wall 0.4 s) |

Gaps are coverage-first: the best known coverage per instance is the maximum served among
valid results (seed solution included); a result below it counts a coverage deficit and no cost
gap; among results at best coverage, gap = cost / best cost − 1. The generator seed solution is
the baseline row: best coverage on 71 of 108, mean gap 29.1 %.

### 6.2 By instance size

| *n* | Limit | OR-Tools gap / wins | Hexaly gap / wins / missed | CW + LS gap / wins / missed | CW gap / missed |
|---|---|---|---|---|---|
| 100 | 60 s | 0.3 % / 16 | 3.4 % / 5 / 5 | 2.7 % / 6 / 1 | 21.3 % / 8 |
| 200 | 60 s | 0.8 % / 18 | 2.0 % / 8 / 12 | 4.3 % / 1 / 4 | 22.0 % / 10 |
| 400 | 120 s | 1.3 % / 12 | 0.6 % / 12 / 10 | 3.2 % / 3 / 6 | 20.4 % / 18 |
| 600 | 180 s | 1.4 % / 12 | 0.6 % / 14 / 15 | 3.2 % / 1 / 11 | 19.4 % / 37 |

Mean time to best, smallest to largest size: OR-Tools 34 → 39 → 94 → 157 s; Hexaly 38 → 47 →
89 → 163 s; CW + LS 27 → 24 → 54 → 86 s; CW ≤ 0.3 s. OR-Tools misses no customer at any size.

### 6.3 By capacity stress

| Stress | OR-Tools gap / wins / missed | Hexaly gap / wins / missed | CW + LS gap / wins / missed | CW gap / missed |
|---|---|---|---|---|
| 60 % | 1.0 % / 18 / 0 | 2.4 % / 12 / 0 | 3.4 % / 6 / 0 | 24.0 % / 0 |
| 85 % | 1.6 % / 13 / 0 | 1.3 % / 21 / 1 | 3.7 % / 2 / 0 | 19.3 % / 2 |
| 105 % | 0.3 % / 27 / 0 | 0.9 % / 6 / 41 | 2.5 % / 3 / 22 | 15.2 % / 71 |

Mean coverage on the over-subscribed cells: OR-Tools 99.3 %, CW + LS 99.1 %, Hexaly 98.8 %,
CW 98.6 %. Differences of one or two customers here are the interesting ones: they are the part
of the fleet capacity a method manages to consolidate.

### 6.4 By time-window profile and spatial family

| Profile | OR-Tools gap / wins | Hexaly gap / wins / missed | CW + LS gap / wins / missed |
|---|---|---|---|
| L (loose) | 0.8 % / 15 | 2.2 % / 15 / 6 | 2.3 % / 6 / 4 |
| M (mixed) | 1.3 % / 21 | 1.8 % / 13 / 17 | 4.0 % / 2 / 8 |
| T (tight) | 0.8 % / 22 | 1.1 % / 11 / 19 | 3.9 % / 3 / 10 |

| Family | OR-Tools gap / wins | Hexaly gap / wins / missed | CW + LS gap / wins / missed |
|---|---|---|---|
| R (uniform) | 1.3 % / 16 | 1.3 % / 16 / 18 | 3.3 % / 4 / 8 |
| C (clustered) | 1.0 % / 18 | 1.9 % / 14 / 11 | 3.6 % / 4 / 5 |
| RC (mixed) | 0.6 % / 24 | 2.0 % / 9 / 13 | 3.1 % / 3 / 9 |

### 6.5 Head to head

| Pair (A vs B) | A serves more / fewer | At equal coverage: A cheaper / dearer | Mean | Median | Range |
|---|---|---|---|---|---|
| Hexaly vs OR-Tools | 0 / 28 | 40 / 40 | +0.5 % | +0.1 % | −8.5 % … +15.3 % |
| Hexaly vs CW + LS | 2 / 19 | 67 / 20 | −1.8 % | −2.5 % | −8.5 % … +8.7 % |
| CW + LS vs OR-Tools | 0 / 19 | 21 / 68 | +2.2 % | +1.8 % | −3.4 % … +10.4 % |
| CW vs CW + LS | 0 / 24 | 0 / 84 | +16.7 % | +15.3 % | +6.0 % … +43.6 % |

The full per-instance table (`results_by_instance.csv`) and the long table with every metric
(`results_long.csv`) are in `results/final/tables/`; the interactive `report.html` adds
performance and coverage profiles, convergence traces and a map gallery.

## 7. Conclusions

* **On cost, Hexaly and OR-Tools are at parity; on coverage, OR-Tools wins.** Head to head on
  the 108 instances, OR-Tools serves more customers on 28 and fewer on none; at equal coverage
  Hexaly is cheaper on 40 and dearer on 40, +0.5 % on average and +0.1 % in median (range −8.5 %
  to +15.3 %). Hexaly's cost gap shrinks with size (3.4 % at *n* = 100 → 0.6 % at *n* = 600)
  while OR-Tools' grows (0.3 % → 1.4 %); by outright best-cost wins it is 16 / 18 / 12 / 12 for
  OR-Tools against 5 / 8 / 12 / 14 for Hexaly by size, i.e. Hexaly is ahead at *n* = 600 and
  level at 400. Under the benchmark's own objective — coverage first — OR-Tools is still the
  reference, because 41 of Hexaly's 42 missed customers are on the over-subscribed (105 %)
  instances, where it reaches the best known coverage on only 9 of 36 (and on those 9 its gap is
  0.9 %).
* **Hexaly beats the own heuristic on cost, not on coverage.** Against CW + local search it is
  cheaper on 67 and dearer on 20 at equal coverage (−1.8 % on average, −2.5 % in median) and
  serves more customers on 2 instances, fewer on 19.
* **The own heuristic is close but not equal.** CW + local search is within 3.3 % on average
  (+2.2 % vs OR-Tools at equal coverage, cheaper on 21, dearer on 68) and at full coverage
  everywhere at 60 % and 85 % stress; the 22 customers it misses are all on 105 % instances,
  where OR-Tools consolidates one or two more customers into the same fleet. Its gap grows with
  tighter windows (2.3 % on L → 3.9 % on T), while Hexaly's shrinks (2.2 % → 1.1 %) and
  OR-Tools' stays flat (0.8 %).
* **Where each solver is strongest.** OR-Tools dominates the mixed RC family (24 best-cost wins
  of 36, 0.6 % gap) and the over-subscribed cells (27 wins of 36 at 105 %). Hexaly matches it on
  the uniform R family (16 wins each, 1.3 % gap each) and leads at 85 % stress (21 wins vs 13,
  1.3 % vs 1.6 % gap): when the fleet is adequate but not slack, its list-based local search
  finds the cheaper plan more often.
* **Both solvers are still improving at *n* = 600** (time to best 157 s of 180 for OR-Tools,
  163 s for Hexaly on average), so the gaps at the largest size say as much about the limit as
  about the methods.
* **Local search is what makes the heuristic usable.** Plain Clarke-Wright is 16.7 % more
  expensive than CW + LS at equal coverage and misses 73 customers, but answers in 0.4 s; a
  first plan or a warm start, not an optimiser.
* **Everything was re-judged.** All 432 results and the 108 seed solutions were re-evaluated
  from their visiting orders by the independent validator; every one is feasible. The equality
  between each solver's own reported (served, cost) and the validator's is asserted by the test
  suite for OR-Tools and Hexaly; this run did not store the solver-side objective per result,
  so that cross-check is a property of the adapters, not a per-result record of this run.
* **The picture is stable across hardware.** The previous publication (2026-09, a 2-core Linux
  box, 2 workers) gave OR-Tools 57 best-cost wins and a 1.2 % gap, Hexaly 46 missed customers
  and 39 wins, CW + LS 24 missed and 12 wins, CW 71 missed. On an Apple M4 Pro with the same
  limits every solver got more iterations per second, and the ranking, the win counts and the
  coverage shortfalls moved by one or two instances at most.

**What this says about the license question.** At one thread and these limits, on a textbook
CVRPTW with a heterogeneous fleet, the free OR-Tools Routing library and Hexaly produce plans of
the same cost; OR-Tools squeezes in the last customer more often when the fleet is short, and
the in-house heuristic is 2–3 % behind both. Hexaly's case is not single-core quality on a
textbook problem — where OR-Tools remains the reference for free — but its modelling style
(plain arithmetic on list variables, where any extra business rule is one more expression
rather than a new Routing dimension or callback) and its default multi-threaded setting, which
this equal-footing table deliberately does not credit. The previous publication's secondary
experiments (not rerun here; see below) measured that second point: with two threads Hexaly
became the cheapest method of the table and nearly closed the coverage gap.

**Recommendations by method.**

* *OR-Tools (free, Apache 2.0).* Best quality in this run within the same time limit; the
  Routing library handles time windows, capacities, heterogeneous fleets and optional customers
  out of the box. Its cost is engineering: modelling in its dimension/callback idiom, C++-side
  matrices to keep it fast from Python, and little control over the search beyond the
  metaheuristic switch. Default choice for a daily planning tool at this scale.
* *Hexaly (commercial).* Behind OR-Tools on coverage in this single-thread run, level on cost
  and ahead at the largest sizes. Its model is 69 code lines against 42 for OR-Tools' Routing
  model and about 900 for the own heuristic: not shorter on a textbook CVRPTW, but every extra
  business rule is one more expression, and it is multi-threaded out of the box. Judge the
  license against the head-to-head above, the two-thread experiment of the previous publication,
  and the side constraints the real problems carry.
* *Own heuristic (Clarke-Wright + local search).* Within 3.3 % of the best known cost on average,
  at best coverage on 89 of 108, in plain Python with full control of every rule. Worth it when
  the business rules do not fit a solver's model, when a plan must be re-optimised incrementally
  in seconds, or when dependencies must stay minimal. Not a replacement for OR-Tools on a
  standard CVRPTW.
* *Clarke-Wright alone.* A 0.4-second answer that is 20.9 % more expensive and misses 73
  customers over the set: a first plan, a warm start or an interactive "what if" estimate, not
  a production optimiser.

**What was not done.** The seven secondary experiments of the 2026-09 publication (hard
windows, penalised objective, disjoint lists, two threads, 360 s at *n* = 600) were not rerun;
their conclusions are quoted from that publication in `conclusions/conclusions.md`. Plots per
solution were skipped during the run and only the report gallery was drawn.

## Appendix A — Reproduction

```bash
python3.11 -m venv .venv && source .venv/bin/activate
pip install --upgrade pip && pip install -r requirements.txt -e ".[dev]"
export HX_LICENSE_PATH=/absolute/path/to/license.dat
bench generate                                                               # instances/, ~2 s
caffeinate -i bench run --out results/final --solvers cw,cw_ls,ortools,hexaly --workers 4 --no-plots
bench report results/final --gallery 3 --basemap esri-gray                  # report.html + tables/*.csv
bench validate results/final/RC-400-T-105/hexaly/solution.json --instance instances/RC-400-T-105.json
```
