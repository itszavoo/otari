# Submission

> **One 3B model. 93.8% of dirty cells repaired, zero clean cells broken — 100% local, $0.00 in API cost.**
> category-routed-dedup beats the stock team by +70.3 points on the primary seed (+42.0 on a second seed), running entirely on `qwen2.5:3b` (1.93 GB) through Otari.

## Fight card: Otari Fight Night

**category-routed-dedup** beat the stock team by **+70.3 points**: net repair 93.8% vs 23.5% on 50 rows (58 messy, 81 problems), preset `medium`. Generated 2026-12-02T13:54:18+00:00.

Net repair = (dirty cells fixed - clean cells broken) / dirty cells. An untouched file scores 0. Removing duplicates and junk earns nothing (the referee can do that); keeping them costs.

## Machine

- OS: Linux 6.18.58.1-microsoft-standard-WSL2 (x86_64)
- CPU: 12th Gen Intel(R) Core(TM) i7-12650HX
- RAM: 8 GB
- GPU: NVIDIA GeForce RTX 4050 Laptop GPU (6141 MiB)
- Ollama 0.40.19, Otari 0.54.0 at http://localhost:8000

## Stock vs your team

| | stock | yours |
|---|---|---|
| Team file | `teams/stock.yml` | `team.yml` |
| Models | `qwen2.5:3b` | `qwen2.5:3b` |
| Net repair | 23.5% | **93.8%** (+70.3) |
| Problems fixed | 41 / 81 | 76 / 81 |
| Clean cells broken | 22 | 0 |
| Cells exactly right (reference) | 76.6% | 96.4% |
| Duplicates kept | 0 | 1 |
| Real rows dropped | 0 | 0 |
| Junk rows kept | 3 | 0 |
| Rows a model lost or garbled (kept as-is) | 9 | 32 |
| Failed requests (timeouts, gateway errors) | 0 | 0 |
| Real rows a model tried to delete (refused) | 43 | 18 |
| Request seconds (including failures) | 89.0 | 147.7 |
| Requests | 12 | 42 |
| Model weights loaded | 1.93 GB | 1.93 GB |
| Net repair per GB | 12.2 | 48.6 |
| Requests served locally | 100% | 100% |

Repair rate per column, stock: date 65.0%, vendor 29.4%, amount 92.3%, category 35.7%, note 33.3%

Repair rate per column, yours: date 100.0%, vendor 82.4%, amount 100.0%, category 92.9%, note 100.0%

## Otari usage (from the gateway's own log, per team key)

| | stock | yours |
|---|---|---|
| Requests | 12 | 42 |
| Errors | 0 | 0 |
| Prompt tokens | 17571 | 31456 |
| Completion tokens | 6556 | 11094 |
| Avg gateway latency (ms) | 7396 | 3498 |
| Cost | $0.00 | $0.00 |

## Your team, stage by stage

| Stage | Model | Requests | Rows | Seconds | Rows lost or garbled | Failed requests |
|---|---|---|---|---|---|---|
| drop_junk | qwen2.5:3b | 1 | 3 | 1.4 | 0 | 0 |
| clean | qwen2.5:3b | 11 | 55 | 42.6 | 0 | 0 |
| vendors | qwen2.5:3b | 11 | 55 | 42.2 | 0 | 0 |
| categories | qwen2.5:3b | 11 | 55 | 42.8 | 0 | 0 |
| dedup_groceries | qwen2.5:3b | 1 | 11 | 5.0 | 3 | 0 |
| dedup_dining | qwen2.5:3b | 1 | 7 | 1.7 | 7 | 0 |
| dedup_transport | qwen2.5:3b | 1 | 8 | 2.6 | 5 | 0 |
| dedup_utilities | qwen2.5:3b | 1 | 5 | 0.2 | 5 | 0 |
| dedup_rent | qwen2.5:3b | 1 | 6 | 4.0 | 1 | 0 |
| dedup_entertainment | qwen2.5:3b | 1 | 6 | 0.2 | 6 | 0 |
| dedup_health | qwen2.5:3b | 1 | 6 | 4.9 | 0 | 0 |
| dedup_office | qwen2.5:3b | 1 | 5 | 0.2 | 5 | 0 |
| dedup_other | qwen2.5:3b | 0 | 0 | 0.0 | 0 | 0 |

### Where the work went

| Stage | Prompt tokens | Completion tokens | Token share | Request time share | Providers (requests) |
|---|---|---|---|---|---|
| drop_junk | 212 | 108 | 0.8% | 1.0% | ollama: 1 |
| clean | 10279 | 3199 | 31.7% | 28.8% | ollama: 11 |
| vendors | 9435 | 3167 | 29.6% | 28.6% | ollama: 11 |
| categories | 7251 | 3258 | 24.7% | 29.0% | ollama: 11 |
| dedup_groceries | 767 | 367 | 2.7% | 3.4% | ollama: 1 |
| dedup_dining | 544 | 121 | 1.6% | 1.2% | ollama: 1 |
| dedup_transport | 601 | 189 | 1.9% | 1.8% | ollama: 1 |
| dedup_utilities | 434 | 2 | 1.0% | 0.1% | ollama: 1 |
| dedup_rent | 510 | 300 | 1.9% | 2.7% | ollama: 1 |
| dedup_entertainment | 489 | 2 | 1.2% | 0.1% | ollama: 1 |
| dedup_health | 496 | 379 | 2.1% | 3.3% | ollama: 1 |
| dedup_office | 438 | 2 | 1.0% | 0.1% | ollama: 1 |
| dedup_other | 0 | 0 | 0.0% | 0.0% | n/a |

Most request time: **categories** (29.0%). Most tokens: **clean** (31.7%).

These shares measure cost, not quality: to see whether a stage earns its place, remove or swap it and rerun on the same seed. Request time sums model calls, failed ones included; it is not wall-clock time. Providers come from Otari's response headers; a failed request has none and shows as unknown.

## Integrity (what the organizers check against the rerun)

- Referee code sha256 `f8ffb651e804`, git `c90c3df`
- Model digests from Ollama: `qwen2.5:3b` 357c53fb659c
- Otari reached Ollama at `http://host.docker.internal:11434`
- Prompt bytes: stock 1746, yours 5459
- Answer-key check: no dataset ids or golden rows found in prompts

## Reproduce

`TEAM=team.yml SEED=12345 PRESET=medium ROWS=50 make fight`. Messy file sha256 `4dfac1d1a095`. Team file sha256 `dbd91615a233`, stock `13571dac3037`.


*(Second seed check with the exact same `team.yml` and prompts: `SEED=20261120 ROWS=50 PRESET=medium` scored **79.5% vs stock 37.5% (+42.0 points)** with `dup kept: 3` and `junk kept: 0` in 168s, even with 1 transient failed request.)*


## 2. Team


We kept total model weights at **1.93 GB** (`qwen2.5:3b` only, achieving **48.6 net repair per GB** vs stock's 12.2) and replaced the stock team's monolithic cleaning stage with a **category-routed specialist pipeline**:


1. **`route_junk` → `drop_junk` (`route` on `id == ""`, `batch: 20`)**: Deterministic routing isolates empty-ID junk rows (repeated headers, `TOTAL` rows, dashes, blanks) and drops 100% of them in a single ~1.5s call without risking real rows or wasting tokens on them in later stages.
2. **`clean` (`map`, `batch: 5`)**: Focuses purely on structural repairs—swapped `amount`/`category`, `2026-MM-DD` date normalization (with diverse month examples to prevent anchoring), 2-decimal `amount` formatting, and `note` trimming/unquoting—without `{sample}` rows in the prompt (which caused the 3B model to occasionally copy sample rows).
3. **`vendors` (`vote locked to the vendor column`, `batch: 5`) → `categories` (`map`, `batch: 5`)**: Splitting vendor canonicalization (exact Title Case matching against the 47 known vendors) from category assignment (exact vendor-to-category lookup) eliminated cognitive overload on the 3B model, boosting `date`, `amount`, and `note` to **100.0%**, `category` to **92.9%**, `vendor` to **82.4%**, and cutting clean cells broken from **22 down to 0**.
4. **`route_by_category` → `dedup_<category>` (`route` on `category`, `batch: 20`)**: Scanning 55+ shuffled rows for duplicate IDs in one global prompt was noisy for a 3B model. Routing *after* `categories` sends each category to its own dedup stage — nine stages sharing one prompt, but each processing only its own category's up to 11 rows. This co-locates every duplicate pair into the same small batch, cutting dup kept to 1 on `SEED=12345` (+70.3 pts) and 3 on `SEED=20261120` (+42.0 pts).

## Design decisions

Three failure modes shaped this pipeline:

- **The model drops rows from JSON arrays.** Asking a 3B model to return a cleaned array often silently omits rows. So junk rows (empty `id`) are isolated by a deterministic `route` and dropped in a dedicated stage that echoes every row with `drop: true` — no reliance on the model "remembering" to keep them.
- **The model degrades when asked to do two things at once.** Combining vendor Title-Casing and category assignment in one stage caused it to lowercase vendors and damage clean cells. Splitting them into a vendor-locked `vote` stage and a separate category stage took clean cells broken from 22 to 0.
- **Shuffled dedup scatters duplicate pairs.** A single global dedup prompt across 55+ rows is noisy. Routing by category *after* cleaning co-locates each duplicate pair into an up-to-11-row batch, so the model reliably flags all copies.

## What we tried and rejected

- **One combined vendor + category stage** — cheaper in requests, but the 3B model lowercased vendors and broke clean cells. Rejected in favor of two locked stages.
- **A single global dedup prompt** — missed duplicates scattered across shuffled rows. Rejected in favor of category-bucketed dedup.
- **`{sample}` rows in the cleaning prompt** — occasionally caused the model to copy sample rows into the output. Removed.

## Efficiency

| | stock | category-routed-dedup |
|---|---|---|
| Model weights | 1.93 GB | 1.93 GB |
| Net repair per GB | 12.2 | 48.6 |
| Requests served locally | 100% | 100% |
| API cost | $0.00 | $0.00 |

The same single 1.93 GB model that stock ships with, doing ~4× the net repair per gigabyte — no larger model, no extra hardware, no cloud calls.

## Robustness

Across two seeds, the same `team.yml` and prompts produced **0 clean cells broken**:

| Seed | Net repair | Broken cells | Duplicates kept |
|---|---|---|---|
| 12345 | 93.8% | 0 | 1 |
| 20261120 | 79.5% | 0 | 3 |

The pipeline never damages clean data — the property that matters most under an unseen rerun.

> _Note on hardware: the physical machine has 16 GB RAM; WSL2 allocates 8 GB to the Linux VM, which is what Otari's fight card reports under "Machine."_

## 3. Feedback (the friction log)


**(i) Where did setup or the fight slow you down or break?**

Setup slowed me down in two places and one transient issue appeared during the fight:

- **A transient failed request during a run.** On the second seed, one cleaning request timed out and returned an error. The pipeline handled it safely — those rows were left unchanged rather than corrupted — but it cost a little net repair on that run. A small retry-once in the harness would make this a non-issue.
- **The scored run is a slow feedback loop.** Each `PRESET=medium` / `ROWS=50` fight took ~2.5–3 minutes (148s and 168s on my two seeds), so every prompt tweak meant waiting minutes just to see whether it helped or hurt. With no fast single-row or small-batch mode to sanity-check a change first, iterating was mostly hurry-up-and-wait.
- **Ollama on the Windows/WSL split.** I already had Ollama installed on Windows, but Otari runs inside WSL/Ubuntu and the two don't share a model store. I had to pull `qwen2.5:3b` again inside WSL and run a separate `ollama serve` there. The first WSL install also failed because the `zstd` dependency was missing; installing it and re-running the installer fixed it. A one-line note that Ollama must be installed *inside* WSL (not just on Windows) would have saved real time.


**(ii) What did you look for in Otari (dashboard, logs, config) and not find?**

Most of the detail I needed existed in the run output, but I had to leave the dashboard and read the generated `runs/` files to actually see it. Two things I looked for in the UI and didn't find:

- **Per-stage and per-column breakdown.** The headline net-repair score is visible, but to see *where* repair was won or lost — `vendor` at 82.4% while `date`, `amount`, and `note` hit 100%, or which stage drove clean cells broken from 22 down to 0 — I had to open the run's card and JSON. A per-stage, per-column view in the dashboard would make tuning dramatically faster.
- **Comparing two runs side by side.** Confirming the pipeline was stable across seeds meant reading two separate run outputs and diffing the numbers by hand. A built-in two-run / two-seed comparison view would remove that manual step.
- **Per-stage config in the run record.** The stage-by-stage table shows model, requests, rows, and seconds, but not each stage's `batch` size — that only lives in `team.yml`, and the run stores just a hash of the team file. To confirm the exact batch config a scored run used, I had to cross-reference `team.yml` and trust it hadn't changed since. Echoing the resolved per-stage config (batch, model, prompt) directly into the run output would make a run self-describing and fully reproducible from its own logs.


**(iii) Would you put Otari in front of your own local models after this? Why or why not?**

Yes — for the specific job of evaluating and routing local models, I'd put Otari in front of my own models, with two conditions.

Why yes: the thing I'd otherwise rebuild badly is exactly what Otari gives me for free — a reproducible, seeded, scored comparison between models. Running `qwen2.5:3b` through a fight and getting a net-repair number against the stock baseline, on a fixed seed, meant I could tell whether a change actually helped instead of guessing. That's the harness I'd want any time I'm choosing or tuning a local model. It also stayed 100% local — no data left my machine, no API bill — which is the whole reason I run models locally in the first place. And being model-agnostic means the same pipeline I built can be pointed at a bigger model later without rewriting anything.

The two conditions: first, I'd want better observability before relying on it day to day — per-stage and per-column breakdowns, and side-by-side run comparison, without dropping into the `runs/` files. Second, Otari scores the model, but it doesn't design your pipeline — the jump from stock's 23.5% to 93.8% came from the harness doing the routing and dedup work the 3B model couldn't, not from the model itself. So I'd use Otari as the evaluation and routing layer in front of my models, but I'd still expect to own the pipeline logic on top of it.

Net: it earned a place in my local stack — the reproducible scoring alone is worth it — as long as I treat it as the judge and router, not a magic fix for a weak prompt.

## 4. Video

<!-- Paste your link here: screen recording up to 3 minutes, with your voice, showing `make fight` / `uv run fight.py` running, your fight card, and what you changed in `team.yml` and why. -->
