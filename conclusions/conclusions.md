# Conclusions — CVRPTW-HF Benchmark, run of 2026-12-03

Conclusions of the full run of 2026-12-03: 108 instances (regenerated the same day from
`configs/generator.default.yaml`, seed 42) × 4 solvers, on an Apple M4 Pro, one thread per job,
wall-clock caps 60 / 60 / 120 / 180 s by size, 4 then 8 parallel workers. The run directory is
`results/final/` (`report.html`, `tables/`, every `solution.json`, `log.jsonl`, `run_meta.json`).
The complete methodology, execution report and result tables are in
[`final_report.md`](final_report.md) / `final_report.pdf`, in this folder. This document is kept
by hand and is not written by `bench`.

## Summary table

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

## What the numbers say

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

## Secondary experiments of the previous publication (2026-09, not rerun)

The 2026-09 publication added seven secondary runs, judged against its main table with
`bench compare`, on a 2-core Linux machine (seed 42, Hexaly 15.0, OR-Tools 9.15). They were not
rerun on 2026-12-03 and their directories are no longer in the repository (git history up to
commit d1fa4ca); their headlines are kept here because they answer questions the main table
cannot:

| Experiment | Question | Headline |
|---|---|---|
| `hexaly_time_windows` | soft (lateness objective) or hard time windows for Hexaly? | soft wins on all three instances; it is the default |
| `hexaly_penalised` | is Hexaly's coverage shortfall an artefact of the lexicographic pair? | no: one scalar objective (cost + P × unserved) missed 56 vs 51, +0.02 % cost |
| `hexaly_dummy` | disjoint vehicle lists or a partition with an uncosted "unserved" list? | dummy list: −1.1 % cost at equal coverage, 46 missed vs 51, best cost on 33 vs 13 → the published formulation |
| `hexaly_2threads` | what does Hexaly gain from its natural multi-threaded setting? | 17 missed vs 46, best cost on 56 vs OR-Tools' 41, −1.0 % vs OR-Tools at equal coverage; not equal footing |
| `n600_360s` | are the *n* = 600 results a statement about the 180 s limit? | no: every time-bound method −0.6 %, differences unchanged (Hexaly vs OR-Tools −1.5 %) |
| `n600_360s_hexaly_disjoint` | the doubled limit for the disjoint formulation | disjoint stays behind dummy-list: 20 missed vs 15, +1.7 % cost |

Thread finding (2026-09-23): Hexaly 15 keeps a model whose optional customers are expressed with
`disjoint(lists)` on one core whatever `nb_threads` says; with `partition(lists)` the parallel
search engages (CPU/wall 0.99 vs 1.96 with `nb_threads = 2` on RC-200-T-105), and the partition
form is maintained about 2.8× faster. An empirical observation about Hexaly 15.0, not documented
behaviour; it is why `unserved: dummy_list` is the default.

## Reproducing this run

```bash
export HX_LICENSE_PATH=/absolute/path/to/license.dat
bench generate
caffeinate -i bench run --out results/final --solvers cw,cw_ls,ortools,hexaly --workers 8 --no-plots
bench report results/final --gallery 3 --basemap esri-gray
```
