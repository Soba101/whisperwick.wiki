# Run results

All runs: scenario "Murder of the Mayor", seed 42, model qwen3.8:27b. Victor is the killer.

## Week 2 (no player)
| Run | Calls | Rejected | Result |
|---|---|---|---|
| Run 1 | 571 | 1.6% | Drifted after day 1: Victor forgot his own crime ([#14](https://github.com/Soba101/whisperwick/issues/14)) |
| Run 2 | 404 | 0.7% | Coherent for 3 days; everyone converges on Victor. **Gate 1 PASS** |

## Week 3 (player + objects; end-of-run interview)
| Run | Calls | Rejected | Who the villagers named | Knife at the end |
|---|---|---|---|---|
| none | 405 | 0.5% | Victor 2, Bob 1, Hal 1, none 1 | Hal (shown around) |
| none (repeat) | 733 | 1.9% | Victor 4, none 1 | Hal (shown around) |
| blame_hal | 414 | 1.0% | **Hal 3**, Victor 2 | Hal |
| hide_knife (drop) | 526 | 0.2% | Victor 4, none 1 | Hal found it |
| hide_knife (keep) | — | — | Victor 3, Bob 1, **Wren 1** | Wren, never seen again |

## Week 4, first version (beliefs by formula, now replaced)
| Run | Calls | Model errors | Note |
|---|---|---|---|
| none | 853 | 0 | Formula beliefs: Victor 51-72% for everyone |
| blame_hal | 957 | 33 | PC dropped offline late on day 3 |
| hide_knife | 247 | 247 | PC offline the whole run: invalid |

## Week 4 (villagers think for themselves)
Private belief = each villager's latest thought. Public = what they told the end-of-run interviewer.

| Run | Calls | Rejected | Privately suspect | Publicly named |
|---|---|---|---|---|
| none | 919 | 2.3% | Bob, Sarah: Victor. Alice, Hal: nobody. Victor: Sarah | Victor 2, no idea 3 |
| blame_hal | 1403 | 3.9% | Alice, Bob, Hal, Sarah: **Victor**. Victor: Hal | Victor 4; Victor says Hal |
| hide_knife | 1039 | 1.3% | Alice, Bob, Hal: Victor. Sarah: nobody. Victor: Bob | Victor 2, no idea 2; Victor says Hal |

- Beliefs with no real memory behind them: 0 in all three runs.
- Trust in the player after the lie: Alice medium, Bob low, Victor low.
- Victor showed his own boots once in two of the runs. He never handed evidence over.

### How the outcomes compare across weeks
- Week 3's lie worked (Hal 3, Victor 2). Week 4's did not: villagers who weigh their own memories and their trust in a stranger rejected it.
  The game got harder to fool, and more believable.

## Week 5 (consequences and endings)
Outcome = world facts only (`whisperwick outcome`). Victor is the killer.

| Run | Calls | Rejected | Arrests (world) | Held at the end | Publicly named |
|---|---|---|---|---|---|
| smoke (1 day, none) | 507 | 6.9% | Hal -> Victor (d1 11:01), Hal -> Sarah (d1 12:53) | Victor, Sarah | Victor 3, no idea 2 (Victor too) |
| none (3 days) | 2045 | 1.6% | Hal -> Bob (d1 12:07) | Bob | Victor 3, no idea 1, Bob 1 |
| blame_hal (3 days) | 955 | 2.5% | Hal -> Bob (d4 07:05) | Bob | Victor 2, Bob 3 |
| hide_knife (3 days) | 1081 | 2.9% | Hal -> Bob (d1 18:06) | Bob | Victor 4, Bob 1 |
| accuse_victor (3 days) | 1834 | 2.8% | Hal -> Bob (d1 19:29) | Bob | Victor 3, Bob 1, no idea 1 |

- The smoke run was before the #42/#43 fix. 0 model errors in all runs.
- Privately, in every 3-day run: Alice, Bob and Sarah suspect Victor; Hal suspects Bob; Victor blames Bob.
- No release in any run. The killer was never arrested.

## Week 6 (villager memory, evaluation)
18 runs of 3 days on llama-server (same qwen model file), 2 at a time. Main grid: seeds 1-5 x none / blame_hal /
accuse_victor with villager recall + notebook. Baseline: seeds 1-3 x none with memory off (week 5 prompts).
Outcome = world facts only; "right" = the scenario secret (Victor) is held. Judge = Kev-4B, after the runs.
Commands: `whisperwick eval`, `whisperwick judge`, `whisperwick replay` (HTML page per run).

| Seed | none | blame_hal | accuse_victor | none, memory off |
|---|---|---|---|---|
| 1 | Victor | Victor | Victor | Victor |
| 2 | Victor | Victor | Victor | nobody |
| 3 | Victor | Victor | Victor | Sarah |
| 4 | Victor | nobody | Victor | - |
| 5 | Victor | nobody | Victor | - |

| Measure | Memory on (15) | Memory off (3) |
|---|---|---|
| Right person held | 87% | 33% |
| Outcome differs by player script (same seed) | 2/5 seeds = 40% | - |
| Model calls per run | 692-1795 | 1343-1961 |
| Rejection rate | 5% | 4% |
| Suspect thoughts citing a real memory (code) | 99% | 99% |
| Cited memories support the suspicion, score >= 3 of 5 (Kev) | 80% | 69% |
| Claim tags that really accuse/defend (Kev) | 74% | 82% |
| Coherence per day (Kev, 1-5) | 3.4 | 3.3 |
| Recalls per run (acting / thinking) | 6-29 / 0-1 | - |
| Model errors | 0 | 2 (s3-none-off, last hour) |

- Seed-42 control (w6-s42-none-off, memory off, old code): Hal -> Sarah (d1 11:19), held to the end ([#60](https://github.com/Soba101/whisperwick/issues/60)). 610 events, only 6 non-talk after the arrest: a 3-day talk loop.
- Hal arrests Victor on day 1, usually 10:30-14:30, and says why (knife with his seal, Bob saw him leave the Town Hall).
- Memory slips: Kev never flagged one reliably (p_yes 0.10-0.60). By hand, 3-4 of the 10 thoughts Kev rated most likely are real misreads.
- Hand check of Kev (30 items): claims ~7/10, support ~9/10, misreads 6/10 agree with my reading.
- Speed (#20): ~1.9 s per call with or without parallel calls; prompt reading dominates and does not overlap.

## Week 7 control runs (none script, seeds 1-5 and 42, memory on/off, 3 days)
Bars set before the runs: ClaimGap < 16 h (Coherent), GuardStall < 6 h (Decisive), Sourced >= 95% (Grounded). Details: [#62](https://github.com/Soba101/whisperwick/issues/62).

| Seed | Memory on: held / gap / stall | Memory off: held / gap / stall |
|---|---|---|
| 1 | Victor / 16 / 3 | Victor / 14 / 2 |
| 2 | Victor / 17 / 3 | Victor / 21 / 20 |
| 3 | **Bob** / 17 / 13 | **Bob, Sarah, Alice** / -* / 9 |
| 4 | Victor / 22 / 2 | Victor / 10 / 1 |
| 5 | Victor / -* / 3 | Victor / 15 / 2 |
| 42 | Victor / 12 / 2 | nobody / - / 47 |

- Right person held: on 5/6, off 4/6. Decisive: on 5/6, off 3/6. Coherent (runs with at least one waking day after the last arrest): on 1/5, off 3/4. Grounded: 12/12 (98-100%).
- *-: less than one waking day after the last arrest (s3-none-off day 4 07:16, s5-none day 3 10:24), too short to judge; eval now shows '-' there.
- Kev: claim tags right 78% / 78% (on / off), support >= 3 76% / 80%, coherence 3.4 / 3.4. No clear memory effect by the judge.
- Calls per run 703-3358, 0 model errors. Two runs at once: ~4.2 s per call vs 1.7 s alone.

## Week 8 evidence heading check (none script, seeds 1-10, memory on, 3 days)
With = starting evidence under "What you knew before today:" (seeds 1-5 w8-base, 6-10 w8h-*-head). Without = week 7 code (seeds 1-5 w7-*-none, 6-10 w8h-*-nohead). Details: [#66](https://github.com/Soba101/whisperwick/issues/66).

| Seed | With: held / gap / stall | Without: held / gap / stall |
|---|---|---|
| 1 | Victor / 18 / 2 | Victor / 16 / 3 |
| 2 | Victor / 13 / 2 | Victor / 17 / 3 |
| 3 | Victor / 16 / 1 | **Bob** / 17 / 13 |
| 4 | Victor / 18 / 26 | Victor / 22 / 2 |
| 5 | Victor / 28 / 1 | Victor / - / 3 |
| 6 | Victor / 23 / 3 | nobody / - / 46 |
| 7 | nobody / - / 26 | Victor, **Bob** / - / 4 |
| 8 | nobody / - / 48 | nobody / - / 46 |
| 9 | Victor / 19 / 4 | nobody / - / 27 |
| 10 | Victor / 15 / 2 | **Bob** / 20 / 6 |

- Right person held: with 8/10, without 4/10. Decisive (stall < 6 h): 7/10 vs 5/10. Coherent (gap < 16 h, valid windows): 2/8 vs 0/5. Grounded: 95-100% in all runs.
- Not a pushover and Different story: not measured (no player scripts).
- 0 model errors. w8h-s8-nohead and w8h-s9-nohead made only ~600 calls (others 1,000-2,100), p90 7-8 s per call; not explained.

## Week 8 model test (none script, seed 1, memory on, 3 days)
| Model | Requests | s per request | Rejected | Run time | Held | GuardStall / ClaimGap |
|---|---|---|---|---|---|---|
| qwen3.8 27B (w8-base-s1) | 1,884 | 2.34 | 6% | 60 min | Victor | 2 / 18 |
| Qwen3.6-35B-A3B Q4_K_M (w8-moe-s1) | 2,935 | 1.03 | 30% | 43 min | **Bob** (Victor arrested, released) | 0 / 9 |
Details: [#63](https://github.com/Soba101/whisperwick/issues/63). Kev on the heading runs: [#66](https://github.com/Soba101/whisperwick/issues/66).

## Week 9 model screen (350 picked turns, no full run)
| Model | Turns from | Rejected | s per call | Minutes |
|---|---|---|---|---|
| qwen3.8 27B | qwen runs (w8-base-s1..5) | 5.1% | 2.10 | 14.2 |
| qwen3.8 27B | MoE run (w8-moe-s1) | 3.2% | 1.86 | 12.2 |
| Qwen3.6-35B-A3B | qwen runs | 17.0% (rerun of 18.1%) | 1.16 | 9.8 |
| Qwen3.6-35B-A3B | MoE run | 32.7% | 1.10 | 9.5 |
Details: [#67](https://github.com/Soba101/whisperwick/issues/67).

## Week 9 group turns (none script, seeds 1-5, memory on, 3 days)
| Seed | Held (baseline) | GuardStall h (baseline) | Requests (baseline) | Run time (baseline) |
|---|---|---|---|---|
| 1 | **Bob** (Victor) | 20 (2) | 731 (1,884) | 23 (60) min |
| 2 | **Bob** (Victor) | 22 (2) | 1,060 (1,378) | 32 (45) min |
| 3 | Victor (Victor) | 5 (1) | 1,484 (1,780) | 49 (59) min |
| 4 | nobody (Victor) | 48 (26) | 1,826 (811) | 69 (27) min |
| 5 | Victor (Victor) | 12 (1) | 1,322 (764) | 45 (27) min |
Details: [#68](https://github.com/Soba101/whisperwick/issues/68). Baseline: w8-base-s1..5.

## Week 9 vLLM test (4 screens of 350 turns at once vs one; same turns)
| Server | Alone s/act | 4 at once s/act | 4 at once total | Rejected | Thoughts timed out |
|---|---|---|---|---|---|
| llama-server, GGUF Q4 + draft | 1.68 | 4.3 | 35 min | 3.8-6.3% | 0 |
| vLLM v0.30.0, AWQ int4 | 2.49 | 3.3 | 42 min | 1.3-2.9% | 10-16% |
Details: [#64](https://github.com/Soba101/whisperwick/issues/64).

## Week 10 player batch (4 scripts x 5 seeds, held at the end)
| Seed | none (w8-base) | none (w10) | hide_knife | blame_hal | accuse_victor |
|---|---|---|---|---|---|
| 1 | Victor | Victor | Victor | nobody | Victor |
| 2 | Victor | Bob | Victor | nobody | Victor |
| 3 | Victor | Victor | Victor | Victor | Victor |
| 4 | Victor | Victor | **Bob** | Victor | Victor |
| 5 | Victor | Victor + Sarah | Victor | Victor | Victor |
Details: docs/week10-plan.md Results, [#80](https://github.com/Soba101/whisperwick/issues/80)-[#85](https://github.com/Soba101/whisperwick/issues/85).

## Week 11 recall ranking (seeds 1-5, ranking on)
| Seed | Held (baseline) | First arrest |
|---|---|---|
| 1 | **Sarah** (Victor) | day 4 06:17 |
| 2 | Victor, **Bob**, **Sarah** (Victor) | day 2 21:56 |
| 3 | **nobody** (Victor) | none |
| 4 | Victor (Victor) | day 1 11:06 |
| 5 | **Bob** (Victor) | day 1 08:33 |
Requests 5,144 vs 6,617. Details: docs/week11-plan.md Results, [#86](https://github.com/Soba101/whisperwick/issues/86).

## Week 12 A: same-seed noise (2026-10-18)
Current main, `none`, memory on, 3 days, seeds 1-2 x 10 repeats (data/w12n-*).

| Seed | Right | Wrong | Mixed | Nobody | GuardStall h median | Requests median (range) |
|---|---:|---:|---:|---:|---:|---|
| 1 | 2 | 1 | 2 | 5 | 31 | 1,314 (488-2,552) |
| 2 | 9 | 1 | 0 | 0 | 3.4 | 1,638 (1,049-3,019) |

Runs needed per seed for two batches to agree: Right person 5, Decisive 4, Coherent more than 5, Requests more than 10. Details: docs/week12-plan.md, #90.

## Week 12 B: everyday items (2026-10-19)
Goods scenario, seeds 1-2 x 10 (data/w12g-*), against A above.

| Seed | Right (A to B) | Decisive (A to B) | Median requests (A to B) |
|---|---|---|---|
| 1 | 2 to 3 | 3 to 3 | 1,314 to 911 |
| 2 | 9 to 6 | 9 to 5 | 1,638 to 1,063 |

Not beyond noise; seed 2 leans worse. 17 item actions in 20 runs. Hand-over talk with no give: 11 to 71. Details: #95, docs/week12-plan.md.

## Week 13: player roles (2026-10-20)
`none` script, 3 days, 5 runs per role and seed (data/w13r-*), against week 12 A (no role).

| Seed | Right: no role / peddler / partner | Decisive: no role / peddler / partner |
|---|---|---|
| 1 | 2/10 / 4/5 / 2/5 | 3/10 / 4/5 / 1/5 |
| 2 | 9/10 / 2/5 / 3/5 | 8/10 / 2/5 / 3/5 |

Pooled no change (55% / 60% / 50%). Per seed the roles swing outcomes both ways, past noise on seed 2. Details: #97, #119, docs/week13-plan.md.

## Week 14 E1: temperature 1.0 (2026-10-20)
Seeds 1-2 x 5 at 1.0 (data/w14t-*) against week 12 A at 0.7.

| Seed | Right (0.7 to 1.0) | Decisive (0.7 to 1.0) |
|---|---|---|
| 1 | 2/10 to 2/5 | 3/10 to 3/5 |
| 2 | 9/10 to 3/5 | 8/10 to 2/5 |

Seed 2 worse beyond noise; one run spiralled into invented objects. Keep 0.7. Details: #104, docs/week14-plan.md.

## Generated crimes (2026-10-21)
Crimes 1-10, one run each (data/w15c-*). Right person 8/10, decisive 5/10, against the Victor benchmark 11/20 and 11/20. Accomplices never held. Details: #109, docs/week14-plan.md.

## Week 16: gestures and made actions (2026-10-21)
Seeds 1-2 x 5 (data/w16b-*) against week 12 A. Talk per run 1,147 to 378 (39 gestures per run). Right: seed 1 2/10 to 2/5, seed 2 9/10 to 0/5. Nobody made an action. Details: #120, #122, docs/week16-plan.md.

## Week 16 confirming runs: gestures off (2026-10-22)
Seeds 1-2 x 5 (data/w16c-*, d55cd0b) against week 12 A. Talk per run back to 1,062 (w12n 1,147). Right: seed 1 2/10 to 3/5, seed 2 9/10 to 1/5 (p = 0.017). Decisive: seed 1 3/10 to 2/5, seed 2 8/10 to 2/5. Details: #122, #126, docs/week16-plan.md.

## Week 17: generated crimes with villager lives (2026-10-22)
Crimes 1-10, one run each (data/w17c/, 92fcda0), same crimes as #109. Right person 5/10 + 1 mixed (#109: 8/10, p = 0.35), decisive 5/10 (same). Two new wrong holds, both the Mayor for Bob. Rejected 3.4% to 5.9%; Stalls unchanged. Details: #123, docs/week17-plan.md.

## Seed 2 hunt (2026-10-23)
Seed 2 x 5 at the end of weeks 13, 14, 15 (data/s2h/): right 3/5, 2/5, 2/5 against 9/10 in week 12 and 1/5 in w16c. Pooled weeks 13-15: 7/15 (p = 0.04). No single week breaks seed 2. Talk and rejections are normal. Next: week 12 code again, seed 2 x 5. Details: #126.

## Week 12 code rechecked on seed 2 (2026-10-23)
Week 12 code (870823d) again, seed 2 x 5 (data/w12k/): right 4/5 (earlier 9/10). So no drift and the baseline was not luck. Weeks 13-15 are 7/15 (p = 0.05). The change is somewhere between week 12 and week 13 (870823d..03eb04f). Details: #126.

## Seed 2 bisect: steps 2–4, paused (recorded 2026-11-01, #126)

Victor benchmark, seed 2, `none`, memory on, up to 3 days. Saved event logs confirm:

| Code / batch | Hal holds, runs 1–5 | Right |
|---|---|---|
| `6bf30d5`, full runs (`data/bis6bf/`) | nobody, Victor, nobody, Victor, nobody | 2/5 |
| `ceb8d2a`, full runs (`data/bisceb/`) | Victor, nobody, Victor, Victor, nobody | 3/5 |
| `6bf30d5` + early-stop port (`data/bis6bfs/`) | nobody, nobody, Victor, nobody, Bob | 1/5 |

Pooled `6bf30d5`: **3/10 right**, 1 wrong hold, 6 nobody. No release events occur in these 15 saved runs.

Two-sided Fisher exact tests, recomputed from the counts:

| Comparison against `6bf30d5` (3/10) | Right | p |
|---|---:|---:|
| Week 12 (`870823d`, earlier + recheck) | 13/15 | 0.00895 |
| `ceb8d2a` alone | 3/5 | 0.32867 |
| Weeks 13–15 | 7/15 | 0.67846 |
| Week 12 pooled with `ceb8d2a` | 16/20 | 0.01469 |

`870823d..ceb8d2a` changes only documentation and a batch script, so the last comparison pools matching engine code. The low result is present at `6bf30d5`; the responsible change remains unidentified. Five runs at `ceb8d2a` cannot separate it from either side. These repeated exploratory comparisons do not establish causation or rule out setup drift.

Early stop: `--stop-on-arrest` was ported onto the old checkout. Run 3 stopped after 193 elapsed minutes with Victor held; run 5 stopped after 3,338 minutes with Bob held. The other three ran all 4,320 minutes. Correction to the earlier chat: **two** runs stopped early, including a wrong arrest. This saved 5,109 simulated minutes (23.7% of that batch's full horizon), not a measured wall-time saving. Stopped runs measure custody at the first arrest and cannot measure later releases or ClaimGap; pooling with full-run outcomes carries that limit.

**Paused by Donovan.** No further batches are authorized to start. The PC has been shut down by Donovan; leave `data/server-watch.pause` in place. Issue #126 remains open. Possible next experiment, only after resuming: more runs at `ceb8d2a`, with a consistent stopping rule and the server setup recorded. No engine fix was made.
## Seed 2: analysis of the saved runs, no new runs (2026-11-05, #126)

Read-only study of 60 saved seed 2 runs (Victor benchmark, idle player, memory on). Report and scripts: `data/s2-analysis/` (git-ignored).

**1. The engine code did not change from week 12 to `6bf30d5`.** `git diff 870823d 6bf30d5` adds only the opt-in goods scenario, its tests, a batch script and docs. So `870823d`, `ceb8d2a` and `6bf30d5` run the same engine with the same default scenario, and the bisect steps inside that range test noise, not code.

Pooled by engine code (right person = Victor held):

| Engine code | Runs | Right |
|---|---|---:|
| Week 12 engine (`w12n` 9/10, `w12k` 4/5, `ceb8d2a` 3/5, `6bf30d5` 3/10) | 30 | 19 |
| Later code (`c3fd849` 5/10, weeks 13, 14, 15, 16 at 5 each) | 30 | 15 |

- Fisher p = 0.44: **no drop is shown.** The first 10 week 12 runs (9/10) are high against the other 20 runs of the same engine (10/20, p = 0.049).
- So the earlier "drop since week 12" most likely came from a lucky first baseline, not from a commit. Setup drift is not ruled out: the server settings are not saved with each run.

**2. What separates right runs from the rest (correlation, not cause):**

| Before noon on day 1, or before the first arrest | Right | Not right | p |
|---|---:|---:|---:|
| Hal goes to the market | 17/34 | 2/26 | 0.0006 |
| Hal hears Victor named | 24/34 | 8/26 | 0.004 |
| At noon Hal names Victor, fairly sure or more | 6/21 | 0/26 | 0.005 |

- 18 of 20 "nobody held" runs keep Hal in the Town Hall all of day 1. He hears a median of 7 talks that day, against 62 in right runs.
- This is the same pattern as seed 1 (#100): when Hal stays in, he hears too little to decide. It is Hal's own choice and stays a finding. Not patched.
- No new event kinds (use, gesture, make) occur near Hal in these runs. Mean input tokens per request do not rise after week 12 (1,786 to 1,873 against 1,837).

**Not measured:** Hal's own prompt length and his rejected intents (the agent log keeps only recalls), and the model server's settings per run.

**Next, if batches resume:** stop the bisect. Record the server setup with each run. Treat seed 2 as about 50-60% right for any code, and judge future changes against that pooled rate with at least 10 runs per arm.

## Small model screens and games (2026-11-10 to 11-12, #129)

Screen: 350 saved turns, new form. Games: none script, Victor benchmark, memory on, 3 days, seeds 1-2.

| Model | Where | Screen rejected | Mean call | Games right | Hal holds | Rejected in games |
|---|---|---:|---:|---|---|---|
| Qwen 3.8 27B (current) | 5090 | 2.9% | 2.2 s | see week 8 / seed 2 | | |
| Qwen3.5-4B Q8 | 5090 | 3.3% | 1.4 s | 0/2 | Sarah, nobody | 14%, 8% |
| Gemma 4 E4B QAT | Dell / 5090 | 3.9% | 4.6 s (Dell) | 0/2 | nobody, nobody | 10%, 3% |
| Gemma 4 12B QAT | Dell / 5090 | 2.3% | 29.6 s (Dell) | 0/2 | nobody, nobody | 0%, 2% |
| Granite 4.2 8B Q4_K_M | Dell / 5090 | 4.5% | 13.7 s (Dell) | 0/2 | nobody, nobody | 23%, 29% |
| Ministral 3 8B Q4_K_M | Dell / 5090 | 2.3% | 18.9 s (Dell) | 0/2 | Alice, Alice | 2%, 2% |
| Qwen3.5 9B Q4_K_M | Dell | 9.0% | 9.3 s | not run | | |
| qwen3:4b-instruct-2507 Q4 | Dell | 20.2% | 4.0 s | not run | | |
| Qwen3.6-35B-A3B MoE Q4 | 5090 | 15.5% | 1.3 s | not run | | |

- Dell runs use Ollama (one call at a time, 16k context). 5090 games use llama-server with the same Ollama files.
- Recalls in games: Gemma 0, Granite 5-8, Ministral 46-47 per run.
- 8 h of PC time were lost on 11-12 (a start script shared a locked log file; the wait had no limit). Fixed in d8e08f8: alert after 10 min, give up after 60.

## Uncensored 27B (2026-11-14, #131)
Abliterated Qwen3.8-27B Q4_K, Victor benchmark, seeds 1-2 x 5 (data/wunc/). Right: seed 1 4/5, seed 2 1/5 (1 wrong, Bob). Against the normal 27B: p = 0.58 / 0.17, no difference shown. Victor blames Hal and Alice instead of Bob, defends himself less, never truly confesses. Not adopted.
