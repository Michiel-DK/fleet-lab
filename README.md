# fleet-lab

**Status: lab, finished (standby).** A finished research record: what was tried on robot-fleet stall analysis, what survived, with the negatives left in. It does not become a service. No further experiments since 6 Nov 2026. The last notebook section is dated 30 Oct 2026; the last change before this README was refreshed on 17 Dec 2026 is from 14 Nov 2026.

A record of experiments on robot-fleet stall analysis, with every number tied to a results file in this tree and the negatives left in. It started as a reinforcement-learning question (can a learned policy beat the simulator's heuristic at recovering stuck robots, and at task assignment) and turned into a diagnostic tool measured on a simulator and on one public real-robot log.

**What survived:** the per-robot time budget, the stall list with its caveat, the blocking number as a comparison between floors, and the hotspot map as a diagnosis of the worst cells after the fact.

**What did not:** everything learned, every hand-written recovery rule, the map as a forecast, routing on the map, early warning of a blockage; keeping less of the log (report by exception, S18): identical, not worth it.

The repo was first named `warehouse-rl`, after the original question (the Python package under `src/` still is), and that question was not answered: the learned recovery policy was killed by its own criterion in Sprint 3 and learned task assignment was never built. Everything after that is what the measurement harness turned up instead.

The work was produced with an agent pipeline, Claude Code lanes with adversarial reviewers behind a test gate, under the rules in `CLAUDE.md`; the commits carry the trailers. Direction, kill criteria, the reward design and every change to a metric were the author's decisions. `docs/PROCESS.md` says what the pipeline did and what the author did.

This page is the summary; the lab notebook, in sprint order, is [docs/notebook.md](docs/notebook.md). The confidence intervals behind each row are in the notebook section the row points to: "Sprint N" and the letters (a) to (y) are its headings, also where another file here says "README (j)" or "README Sprint 5". The notebook was moved out of this page unchanged, so "this README" in it means the notebook, and the file paths and links in it are written from the repository root.

## What was tried, and what survived

| Experiment | Result | Where |
|---|---|---|
| Learned stuck recovery (double DQN, warm start, priced abandons) | Killed. The net abandoned every stuck task: 0 deliveries against the timeout baseline | Sprint 3 |
| Learned task assignment, the original question | Never built. Plan and kill criteria in `docs/SCOPE.md` Sprint 4 | SCOPE |
| Dispatch that skips frozen robots (stuck-aware CTA), routing around other robots (`cta_care`) | Within noise, with one small loss. Stuck-aware dispatch: paired delta against CTA inside +/-0.7 lines/h at every breakdown rate (-0.43 at rate 1, the only CI that excludes 0). `cta_care`: -1.54 to +0.24 lines/h across fleet sizes, every CI contains 0 | Sprint 2 |
| Hand-written recovery rules and a call-a-human rung, against the simulator's timeout | None beats the timeout at a plausible breakdown rate (1 to 2 per robot-hour). One tuned rule is ahead at rate 8 (+0.86, CI +0.19 to +1.54, 1 of 32 comparisons); call-human is below the timeout at every rate | Sprint 3 |
| A hotspot map (decayed) against the plain stall count of the same hour (persistence) | Within noise: precision 0.925 against 0.932 at the top 20 cells | (j) |
| The same map against the true bad cells (floor truth) | Precision 0.965 at the top 20 cells, recall 0.241; 44% of the bad cells are never driven over | S8B |
| Routing robots around the map | 15.6% of the floor's loss recovered, CI includes 0; an oracle that knows the floor gets 22.7% | Sprint 8, (a) |
| Routing on a sticky floor (p 0.9-0.99), dose over the map weight | The best fixed weight in the tables (32) recovers 11.1% of the floor's loss, against 15.9% for the oracle at weight 4. Not in the tables: a map run at weight 64 and an oracle run at weight 32, both in `results/closed_loop_sticky/`; the overview page shows that oracle at 26.9% (22.4% to 31.4%) | Sprint 8, sticky; `docs/overview/` |
| Tuning the map-to-cost transform by random search, held out | Mixed. Beats the weight-4 map at p 0.9-0.99, worse than weight 32 at p 0.8-0.95 | Sprint 8, guidance |
| Lessons that persist (a hot cell still hot next window) against chance | Above chance at every window: 18 of 25 against a chance mean of 0.241, lift 2.99; no CI | Sprint 8, lessons |
| Early warning of a blockage the planner cannot see | Not solved. Best while open: the map catches 6 of 50 at 177.8 false alarms per zone-hour; CUSUM 2 of 50 at none | (k), (n), (t), (u) |
| A false-alarm gate on the map's forecasts | 1,391 false forecasts on an undisturbed run become 2 or 5, and recall goes with them: 1 of 50 cells | (l) |
| Per-robot time budget | Stuck time under the bounded station rule (S14A): 20.81% of AGV time on an undisturbed floor, 32.95% on a sticky one; real log 0.675%. The first rule gave 20.81%, 32.05% and 0.42% | (s); first rule (o), (q) |
| A stall list that leaves station stops out | Real log, same bounded rule (S14A): stuck runs 567 to 6, both labelled stops kept. A plain 60 s timer gets 10 runs with the same hits | (r), (s), (w1) |
| Keeping less of the log (report by exception, S18) | Identical, not worth it. At a 30 s heartbeat every answer is identical at the first identical rung on both runs, but the reduced log gzips only 1.1820 times smaller than gzip of the full log on the simulator (line ratio 1.5021) and 1.0001 times on the real log (line ratio 1.0003), below the 3:1 reference | (y) |
| "Blocked by" only when the neighbour is on the robot's route | 8% to 31% of neighbour-cause episodes have the neighbour on the route | (v) |
| A blocking number per shift | Three times higher on the sticky floor; rank correlation 0.04 with truth stuck time, so not a validated gauge | (p), (w2) |
| The real log's own records as labels (ROS diagnostics, dispatcher events) | Mixed. Component errors cover 0.19% of the span and give the two uncaused stalls no cause: one stays uncaused, the other is filed as a robot fault on 1 s of overlap. With those errors counted as faults, the bounded rule's real-log stuck time is 0.48% and its stuck runs 4. Two stalls, not a rate | (x1), (x2), (x3) |

## Speed and coverage

| | Figure | Where |
|---|---|---|
| Batch ingest | 2,789 messages per second, 6,912,000 messages, 96 robots (8 zones x 12), one laptop | `results/fleet/benchmark.json` |
| Re-grading an eight-hour shift | 4.4 to 4.7 s | Sprint 14E |
| Real log | 132,838 rows read, 0 rejected by our parser | (q) |

The reject count is against our own contract, and that contract is a format check, not a quality check. The dataset's authors removed 2,959 of 140,386 raw rows (2.1%) before publishing; run on the raw table, our parser rejects none of them (x3). The live Kafka leg of the benchmark runs at the emitter's pace, not at a limit.

## Tested on

| Source | What it is |
|---|---|
| TA-RWARE simulator, medium map | 8 AGVs and 4 pickers, synthetic, emitted as VDA 5050-shaped JSON lines by `fleet/emit.py` |
| MoRoOp (Klein and Jeong 2026, arXiv 2610.02428, CC BY 4.0) | one wheel.me robot in a lab, nine 8-hour shifts, four named positions, through `fleet/adapters/moroop.py` |

Nothing else. A log in any other shape needs an adapter like the MoRoOp one; the ingester accepts the contract in `docs/SCOPE.md` "S5A" and nothing else. Before running anything on your own log, check it field by field:

```sh
.venv/bin/python fleet/check_log.py --glob 'DIR/*.jsonl.gz'
```

It prints one row per required field and a verdict line, exit 0 on a match and 2 otherwise. The ingester refuses a log the same way when fewer than `--min-accepted` of its lines parse; pass `--once --min-accepted 0.5` on a plain folder of files, because without `--once` a folder with no emitter ledger never ends and the default never fires (S17A lane report, open point). One robot on four positions cannot produce a map, a congestion figure or a blockage, so every claim about those is simulator-only.

## Run it on your own log

```sh
.venv/bin/python fleet/run_on_log.py --glob 'DIR/*.jsonl.gz' --stations PATH [--out DIR] [--station-radius N] [--servicing-max-s S|auto]
```

It needs a log in the fleet-state contract (`docs/SCOPE.md` "S5A", files named `zone<z>-<nnn>.jsonl.gz`) and a stations file, `{"stations": [[x, y], ...], "shelves": [[x, y], ...]}`, with cells in the log's grid (example: `fleet/data/moroop/stations.json`). It runs `fleet/check_log.py`, `fleet/ingest.py`, `fleet/timebudget.py`, `fleet/deadlock.py` (on a copy of the store) and `fleet/report.py` in that order, stops at the first step that fails with that step's exit code, and refuses an `--out` that is not empty (exit 2; the default is `fleet/data/<log directory name>-run-on-log`). It writes five outputs into `--out`: `check_log.txt`, `store/`, `timebudget.json`, `blocking.json` and `report.md`, which starts with a header (input glob and line count, stations file, the commit of each step's script).

Descriptive, not graded: this log carries no right answers, so no figure here is a hit rate. The blocking number compares shifts; it does not say where.

Negative cell coordinates are accepted: `hotspots.png`, which the last step (`fleet/report.py`) also draws, starts its grid at the lowest coordinate when that is below 0, and its axes show the log's own cells. Before 29 Dec 2026 that step exited 1 with an `IndexError` on MoRoOp shift 1; on other logs a negative cell could be drawn at the wrong place. `fleet/tests/test_fleet_run_on_log.py` now expects exit 0 on that shift.

A log in any other shape needs an adapter; `fleet/adapters/moroop.py` is the worked example.

## Reproducing

- `./scripts/setup.sh` fetches the two vendored packages (both MIT) at pinned commits. The simulator numbers here are macOS arm64 numbers; Linux gives different absolute values from the A* tie-break and the same paired comparisons (`docs/PLATFORM.md`).
- The raw simulator streams (about 2.5 GB) are not in the repo. `fleet/emit.py` regenerates them from the seeds named in each section. The results files they produced are in `results/`.
- MoRoOp is downloaded from Hugging Face (dataset `Self-Organizing-Production-Logistics/MoRoOp`, revision 1.0.1, fetched by `fleet/adapters/moroop.py`; the raw and converted files are not committed); only the derived stations file `fleet/data/moroop/stations.json` is. No client data is in this repo and none will be.
- Every lane and literature report cited from here is under `reports/`. The gate is `.venv/bin/python -m unittest discover -s tests`.

## Reading further

`docs/PROCESS.md` (how the work was produced, what the agents did and what the author did), `docs/SCOPE.md` (plan, decisions, kill criteria, open questions), `docs/LITERATURE.md` (what was already known before each build, with the standard names), `docs/COMPETITION.md` (which of these capabilities vendors document, every cell dated with its URL, absences only from documentation trees), `docs/DEMO.md` (the pipeline end to end on a laptop), `docs/overview/` and `docs/replay/` (pages built from the results).
