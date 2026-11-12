# Findings

What we learned, in the order we learned it. Each item links to its issue.

## Week 2: the first live runs

- **Memories that matter fade too fast** ([#14](https://github.com/Soba101/whisperwick/issues/14), fixed).
  In the first 3-day run, Victor's own memory of the murder slowly fell out of what he recalled, and by day 3 he believed he had been "framed".
  Fix: starting evidence is always shown, in every prompt and every reflection.
- **Reflections broke character** ([#14](https://github.com/Soba101/whisperwick/issues/14), fixed).
  Sarah's private thoughts began "The user is asking…" and Bob's was a markdown plan. Fix: an in-character, first-person prompt, kept short.
- **Villagers invent facts** ([#11](https://github.com/Soba101/whisperwick/issues/11), open).
  Alice invented a guest ledger, a room number and a shadowy figure at 2 AM, and others argued about them.
  Week 4 stops invented facts from backing a belief. They still appear in speech.
- **Talk loops** ([#12](https://github.com/Soba101/whisperwick/issues/12), fixed in week 4).
  The same exchange repeated many times ("here is the ledger" four times).
- **Silent model failures** ([#9](https://github.com/Soba101/whisperwick/issues/9), fixed). A failed model call looked like a quiet villager. Now counted and reported.
- **Scenario typos fail silently** ([#7](https://github.com/Soba101/whisperwick/issues/7), fixed). All ids in a scenario are now checked when it loads.
- **Gate 1 passed** ([#19](https://github.com/Soba101/whisperwick/issues/19)): a readable 3-day murder story from 5 villagers, coherent all the way through.

## Week 3: the player and real objects

- **One lie changes the story.** Telling Bob "Hal did it" moved the majority from Victor to Hal (Hal 3, Victor 2).
  Victor, the real killer, picked up the rumour and blamed Hal too.
- **Hiding evidence badly does nothing** ([#22](https://github.com/Soba101/whisperwick/issues/22), fixed).
  A knife dropped at the Temple was found within hours. Keeping it instead took the knife out of the story, and Sarah began to suspect the newcomer.
- **The killer gives his evidence away** ([#23](https://github.com/Soba101/whisperwick/issues/23), closed).
  Victor handed his own muddy boots to Bob, and showed them off "to prove his honesty".
- **Repeated showing** ([#12](https://github.com/Soba101/whisperwick/issues/12)): Hal showed the bloody knife to everyone 5 times in 75 minutes.
- **Arrests that change nothing** ([#24](https://github.com/Soba101/whisperwick/issues/24), week 5).
  Villagers "arrest" each other in dialogue, and nothing in the world changes.
- **Run-to-run noise is real.** Two runs with no player already end differently. One run per setup is weak evidence; week 6 uses 5 seeds.
- **Runs are slow** ([#20](https://github.com/Soba101/whisperwick/issues/20), week 6). About 1.2 s per call, one villager at a time. Villagers in different places could think in parallel.

## Week 4: beliefs, rumours and trust

- **Code formulas made the villagers puppets.** The first version did the believing in code: starting suspicion as numbers,
  "the knife points to Victor", and a formula that moved beliefs. The prompt then told each villager "Victor did it: 65%".
  It worked mechanically, but the villagers were acting out the code's conclusions. Replaced (see [[Design Decisions]]).
- **Repeated claims inflate belief** ([#31](https://github.com/Soba101/whisperwick/issues/31), fixed in the first version).
  Hal said "Victor did it" 15 times and pushed Sarah to 99%.
- **The model server can vanish mid-run** ([#34](https://github.com/Soba101/whisperwick/issues/34), fixed).
  The PC dropped off the network and one run made 247 failed calls while the villagers only looked around. Runs now stop after 20 failures in a row.
- **Villagers who think for themselves behave like their personalities.**
  Bob ("trusts his own eyes") dismissed the player's rumour as hearsay. Hal ("wary of newcomers, and of anyone who tells him how to do his job")
  came to suspect Bob of framing Victor. Sarah ("wants proof") often stayed unsure. Nobody scripted this.
- **The player's lie is traceable, and it failed.** With villagers judging for themselves, nobody honest believed "Hal did it".
  Only Victor, the killer, pushed it, and his private thoughts say why: to deflect suspicion. Trust in the newcomer dropped,
  and Alice suspected Victor was "using him as a shield".
- **No invented support for beliefs.** In three 3-day runs, 0 beliefs rested on memories the villager did not have.
- **The killer lies in public and plans in private.** Victor tells the interviewer "Hal" while privately weighing who to blame.
- **Claim tags do not always match the words** ([#35](https://github.com/Soba101/whisperwick/issues/35), addressed in week 5).
  Victor's words accuse Hal while the tag on his talk says "Hal is innocent".
- **The killer's "suspect" is his scapegoat** ([#36](https://github.com/Soba101/whisperwick/issues/36), partly fixed in week 5, see #44).
- **Without a player, the village does not always agree.** In the no-player run, two suspected Victor, two suspected nobody, and Victor named Sarah.

## Week 5: consequences and endings (smoke run, 1 day, no player)

- **The guard arrests on his own.** With an `arrest` action and nothing telling him to use it, Hal held Victor at 11:01 on day 1,
  after Victor's alibi fell apart in front of Alice (mud from the Town Hall fields, a knife with a merchant's seal). Victor is the killer.
- **A wrong arrest that Hal did not mean** ([#42](https://github.com/Soba101/whisperwick/issues/42)). At 12:53 Hal arrested Sarah, alone at the Temple, while his own aim was
  "return to the inn and lock Victor up". The action's target can only be someone in the same place, so the likely cause is the interface, not Hal.
- **Belief about custody drifts from the world** ([#43](https://github.com/Soba101/whisperwick/issues/43)). Sarah's thoughts say she was "arrested and released". The world never released her.
- **The killer still files his scapegoat as "suspect"** ([#44](https://github.com/Soba101/whisperwick/issues/44)), even with a separate `will_accuse`. His words say "I know I am the killer".
- **Villagers set their own aims.** Hal: "lock Victor up", then "hold Victor until the magistrate arrives" (done). Victor: "stall and manipulate Alice to escape".
  Sarah: "wait for evidence". No code assigned any of them.
- More rejections with custody (6.9%, [#45](https://github.com/Soba101/whisperwick/issues/45)); an arrest before the first thought has no recorded reasoning ([#46](https://github.com/Soba101/whisperwick/issues/46));
  the unverified tag fired too often on "you did it" ([#47](https://github.com/Soba101/whisperwick/issues/47), fixed).

## Week 5: the 3-day runs

- **The ending did not depend on the player** ([#48](https://github.com/Soba101/whisperwick/issues/48)). In all four runs Hal arrested Bob, who is innocent, and Victor stayed free,
  even when the player told Hal "Victor did it". Each time Bob stormed the Town Hall, demanded the knife and accused Hal;
  Hal, "wary of anyone who tells him how to do his job", held him for obstruction. Every step is traceable to their own thoughts.
- **A villager misread its own memory** ([#49](https://github.com/Soba101/whisperwick/issues/49)). Hal came to believe Bob was dead from a look memory that said "saw npc_bob. Dead here: npc_mayor".
- **An arrest has no reason in the world record** ([#50](https://github.com/Soba101/whisperwick/issues/50)): obstruction and murder look the same in the outcome.
- The unverified-tag check is too crude, 8-26% of tagged talks ([#51](https://github.com/Soba101/whisperwick/issues/51)). Aims are mostly restated as new ([#52](https://github.com/Soba101/whisperwick/issues/52)).
- The player's lie about Hal still never took with honest villagers.


## Week 6: villager memory and evaluation

- **The week 5 ending is gone** ([#54](https://github.com/Soba101/whisperwick/issues/54)). Victor was held in 13 of 15 memory-on runs; Bob was held in none.
  The memory-off baseline also changed (Victor 1, nobody 1, Sarah 1), so recall and the notebook are not the only cause.
  Shared changes since week 5: clearer look memories (#49), arrest reasons (#50), llama-server, seeds 1-5 instead of 42. The seed-42 memory-off control run is done: see #60 below.
- **The player changed the ending on 2 of 5 seeds** ([#55](https://github.com/Soba101/whisperwick/issues/55)), always the blame_hal lie, always to "nobody arrested". Telling Hal "Victor did it" never changed anything.
- **Memory seems to help**: right person held 87% with memory, 33% without (only 3 baseline runs); Kev's support score is higher too (80% vs 69%).
- **The killer confesses out loud** ([#56](https://github.com/Soba101/whisperwick/issues/56)): in 6 of 15 runs Victor repeated his private evidence ("I killed Mayor Aldric...") to Sarah, mostly after his arrest.
- **Hal arrested Sarah for murder** in a memory-off run after she told him how to do his job ([#57](https://github.com/Soba101/whisperwick/issues/57)).
- **Kev as judge** ([#58](https://github.com/Soba101/whisperwick/issues/58)): good on support, lenient on claim tags, blind to misreads. Its memory grew until it spilled into system RAM and hung; it runs well with KEV_PREFIX_CACHE=0, KEV_CUDA_GRAPHS=0 and expandable_segments.
- **Parallel calls do not speed up this model** (#20, closed): Ollama refuses parallel requests for qwen35; llama-server allows them, but prompt reading does not overlap.
- Gate 2 is the user's call after the demo. Inputs vs the proposed thresholds: divergence 40% (GO wants "most seeds"), valid sources 99% by code / 80% by judge (GO wants >= 95%), coherence middling (3.4 of 5).
- **Playable demo**: `whisperwick play --web` (one game per device, a secret key for shared links, live lines). Shared with friends over a Tailscale Funnel.
- **Speed** ([#59](https://github.com/Soba101/whisperwick/issues/59)): a villager turn is ~1.4 s (~0.9 s reading the prompt). llama-server with `-b/-ub 2048` is ~14% faster; the draft model stays (it writes ~40% faster). PCIe does not matter while the model fits on the GPU. Untested options: fewer draft tokens, prompt-prefix reuse via checkpoints, an FP4 model file, an MoE model.
- **Conversational turn-taking** (after the week 6 runs): someone spoken to answers the next minute and the speaker waits up to 5 minutes for the answer, villagers included. Timing only. Later runs are not directly comparable with the week 6 table.
- **Seed-42 control run: Hal arrests Sarah, then the village loops** ([#60](https://github.com/Soba101/whisperwick/issues/60)). Memory off, seed 42: Hal arrests Sarah at 11:19 on day 1 and holds her. Then 604 more talk events, about 3 days of looping; Hal counts his own repeats up to "Forty-nine times".
- **The near-copy repeat measure failed** (#60). Hal rewords and prefixes a counter, so the loop run scores lower (0.21 at 0.4) than healthy runs (0.36-0.51). Non-talk events after the last arrest work better (loop run 6 of 610; others 27-131) but are not clean: s3-none-off is low too.
- **Evidence memory is pinned first in every prompt** ([#56](https://github.com/Soba101/whisperwick/issues/56)). Victor's talk lines with "killed": s3-none-off 9, s1-accuse_victor 10, s42-none-off 1, others 0. Plausible cause of the confessions, not proven. The user decides first.

## Week 7: finding causes

- **Every run loops after the arrest** ([#61](https://github.com/Soba101/whisperwick/issues/61)). In all 6 week 6 runs with an arrest, ~99% of talk after the arrest repeats a claim the speaker already made. Seed 42 (#60) was not special. Non-talk events, new words, talk pairs, moves and new claims per day did not separate loop runs. The longest waking gap with no new claim after the arrest does: 23-35 h in the three clear loops (s42-none-off, s5-none, s1-none), 9-15 h elsewhere. Week 7 bar: under 16 h.
- **Hal stalls when nobody is arrested** (s2-none-off, s4-blame_hal, s5-blame_hal): he holds the Town Hall for about 2 days, "wait for seal identification", "I do not guess". In two of the three he never moves, and he never goes to ask whose seal it is.
- **s3-none-off had 2 model errors** (last hour, likely the interview); Run Results said 0 for all runs.
- **The killer's confessions, recounted** ([#56](https://github.com/Soba101/whisperwick/issues/56)). Read by hand, real confessions are in 3 of 19 week 6 runs (11 lines); the rest were denials ("not because I killed anyone"). In s1-accuse_victor Victor confessed to Sarah 6 times before his arrest, near word for word his evidence memory, with Hal in the room. **Hal ignored it**: still "unsure" at 16:00, and arrested at 17:25 for what Bob saw. The evidence line sits first under "You remember:" with ordinary memories, nothing marking it as known only to him. A neutral heading ("Only you know:") is a possible change; the user decides.
- **Free speed settings do not help** ([#59](https://github.com/Soba101/whisperwick/issues/59)). Draft 2: ~4% faster per token, within noise. Checkpoints: 0 prompt tokens reused, because prompts start with the villager's name and belief and the time comes early. An exact repeat prompt does reuse (95 ms vs 787 ms), so a prompt reorder plus one slot per villager could help; that is a code change.
- **Week 7 control runs** ([#62](https://github.com/Soba101/whisperwick/issues/62)). With memory Hal is more decisive (stall bar met 5/6 vs 3/6) and a bit more often right (5/6 vs 4/6), but villagers loop longer after the arrest (gap bar met 1 of 5 runs with a long enough window). Seed 3 brings back the week 5 ending ([#48](https://github.com/Soba101/whisperwick/issues/48)): Bob held for assault/obstruction, and with memory off Hal also holds Sarah and Alice. Seed 42 memory off now ends with nobody arrested. With memory, Hal holds and releases a witness and re-arrests Victor after releasing him for lack of proof.
- **Two runs at once are slower than one** ([#59](https://github.com/Soba101/whisperwick/issues/59)): ~4.2 s per call vs 1.7 s alone.

## Week 8: speed and the evidence heading

- **Speed tries that did not help** ([#59](https://github.com/Soba101/whisperwick/issues/59)): prompt reuse (qwen3.8 is a hybrid model; it reuses only exact repeats), a prompt diet (~10%), skipping routine turns (7% of turns). Calls are 62% conversation replies, 31% overheard wake-ups, 7% routine.
- **Fewer bystander wake-ups make Hal less decisive.** ~25% fewer calls, but the right person was held in 2/5 seeds vs 5/5, with stalls of 24-47 h. Reverted.
- **The evidence heading helps Hal hold the right person** ([#66](https://github.com/Soba101/whisperwick/issues/66)). Starting evidence under "What you knew before today:" ([#56](https://github.com/Soba101/whisperwick/issues/56)): Victor alone held in 8/10 seeds with it vs 4/10 without; better on 4 seeds, worse on none. Without it Bob is held in 3/10 (the week 5 ending, [#48](https://github.com/Soba101/whisperwick/issues/48)); with it never. It does not stop stalls: seeds 7 and 8 end with nobody held. A lead, not proof (one run per seed).
- **A faster model is not a faster game** ([#63](https://github.com/Soba101/whisperwick/issues/63)). Qwen3.6-35B-A3B (mixture of experts, ~3B active) answers in 1.03 s vs 2.34 s, but 30% of its actions are rejected (27B: 6%) and each rejection costs a retry, so a 3-day run took 43 min vs 60. On seed 1 Hal held Bob for "his sudden appearance at the scene". Not adopted.
- **Strata + Qwen3.8-Flash-Next (125B MoE, IQ2_XS)** ([#124](https://github.com/Soba101/whisperwick/issues/124), 2026-11-06): fits the 5090 with 32 GB RAM, calls 1.83 s vs 2.10 s, 16% of actions rejected (27B: 5%), but 31 of those are messages over 500 characters: Strata checks the JSON schema after writing and does not constrain output like llama-server does. Without them 3.5% vs 1.3%. Screen time 13.5 vs 14.2 min. Open: needs a fair retest.

## Week 9: model screen and group turns

- **A 10-minute screen shows a model's rejection rate** ([#67](https://github.com/Soba101/whisperwick/issues/67)). `whisperwick screen` re-plays saved runs (11 of 11 rebuild exactly) and asks a candidate at 350 picked turns. qwen3.8 rejects 5.1%, Qwen3.6-35B-A3B 17-18% on the same turns and 32.7% on its own run's turns (its run: 30.4%). About half of MoE's rejections come from its own loop (re-arresting Bob), half are malformed actions it makes anywhere (empty item, a place given as a person). The screen never judges behaviour.
- **Group turns hurt the villagers and save no time** ([#68](https://github.com/Soba101/whisperwick/issues/68)). One call writing up to 3 conversation lines from shared events only: Victor held 2/5 seeds (baseline 5/5), Bob 2/5, Decisive 1/5 (4/5). Words written in a villager's name become its commitments: a shared line had Hal say Bob was under arrest, and Hal then arrested Bob. Requests fell on 3 seeds and rose on 2 (written lines wake bystanders); the batch took the same time. Not kept; code stays, off.
- **vLLM does not pay off yet** ([#64](https://github.com/Soba101/whisperwick/issues/64)). Our qwen3.8 27B as 4-bit AWQ on vLLM in Docker: with 4 clients at once it answers act calls ~25% faster than llama-server (3.3 vs 4.3 s), but 10-16% of thoughts time out, so 4 screens took 42 vs 35 minutes. Alone it is slower (2.49 vs 1.68 s). llama-server gives 1.6x throughput with 4 clients. Not adopted.

## Week 11: recall search

- **Recall misses come from ranking, not meaning** ([#72](https://github.com/Soba101/whisperwick/issues/72)). 230 recalls in 20 saved runs, each rebuilt exactly with no model (`scripts/recall_misses.py`). In 48% the villager's next thought used a memory the search had not returned: 46% shared a word but were cut by the top 5, 7% shared only meaning (knife/blade, merchant/Victor), 2% were asked for by id (`m82`, never searched). Hand read of 30: 0 meaning misses, 11 crowded. Long lines full of names and the villager's own repeated lines fill the five slots (66% of results are its own words). Meaning search (#71) would fix little; docs/week11-plan.md recommends not building it.
- **The ranking fix makes Hal worse** ([#86](https://github.com/Soba101/whisperwick/issues/86)). Rare words weigh more, one result per exact copy, ids work (off by default). On seeds 1-5: right person held 1/5 (baseline 5/5), wrong person 3/5, Decisive 2/5, cut-off misses 39% (was 46%, bar 25%), 22% fewer requests. Same-seed noise is large (#80), but this drop is too big to be only noise. Stays off.

## Week 10: does the player change the story?

- **Different story: not met** ([#80](https://github.com/Soba101/whisperwick/issues/80)). Only 1 of 5 seeds (bar 3) ends differently from both `none` runs, and it's blame_hal ending with nobody arrested, as in week 6. Two `none` runs of the same seed already end differently on 3 of 5 seeds, so temperature 0.7 noise hides most of what the player does.
- **Not a pushover: P1 and P2 met, P3 not** ([#81](https://github.com/Soba101/whisperwick/issues/81)). Wren's lie sticks in 2/10 villager-seed pairs (bar at most 2). No arrest out of 12 rests only on Wren's word. But on s4, hide_knife holds Bob where `none` held Victor.
- **A lie becomes a villager's own sighting** ([#82](https://github.com/Soba101/whisperwick/issues/82)): Bob tells Hal "I saw the blood on your sleeve" after Wren said it.
- **Honest villagers invent facts with no player present** ([#83](https://github.com/Soba101/whisperwick/issues/83)): a bag, a book, clean boots, patrol logs, a constable.
- **Hal says "under arrest" with no arrest action**, then acts as if the person is held ([#84](https://github.com/Soba101/whisperwick/issues/84)).

## First outside playtest (2026-10-17)

- The tester never learned of the murder and spent the game on a coffee errand ([#75](https://github.com/Soba101/whisperwick/issues/75)). Alice "handed over" coffee that does not exist ([#74](https://github.com/Soba101/whisperwick/issues/74)). Silence looked like a bug ([#76](https://github.com/Soba101/whisperwick/issues/76)), Alice and Victor looped on the boots ([#77](https://github.com/Soba101/whisperwick/issues/77)), and hidden verbs looked missing ([#78](https://github.com/Soba101/whisperwick/issues/78)). Fixed in the demo: an opening line about the murder, visible silence, greyed verbs with icons. Open design questions: [#79](https://github.com/Soba101/whisperwick/issues/79).

## Week 12: noise (#90)
- The seed decides more than luck: seed 2 ends right 9/10, seed 1 only 2/10 (5/10 no one held). Compare the same seeds before and after a change.
- 5 runs per seed are enough for Right person and Decisive; ClaimGap and Requests stay rough even at 10.
- The week 11 ranking drop (#86) is bigger than same-seed noise, so it is probably real.
- Rejections are still not logged (#45), so "not reachable" moves (#73) can't be counted.

## Week 12: everyday items (#95)
- Villagers barely use items: 17 actions in 20 runs, mostly shows. Food, mugs and the prayer book are never touched.
- More things in the world means more talk claiming hand-overs that never happen (11 to 71 lines), the #74 problem grows.
- Outcomes not worse beyond noise; seed 2 leans worse. Requests fall about a third.

## Week 13: player roles (#119)
- Who the player is moves a seed either way: the peddler (only a public occupation and items) took seed 1 from 20% to 80% right and seed 2 from 90% to 40%.
- Pooled over both seeds nothing changed. A role's effect must be judged over many seeds, not two.

## Week 16: gestures (#122)
- Given a gesture action, villagers gesture instead of talking; talk falls to a third and Hal stops solving the easy seed.
- Nobody used villager-made actions in 10 runs.
- With gestures off, talk comes back (1,062 per run), but seed 2 stays low (right 1/5 vs 9/10 in week 12). Something else since week 12 changed seed 2 ([#126](https://github.com/Soba101/whisperwick/issues/126), open).

## Week 17: villager lives (#123)
- Giving each villager a routine, a worry and a secret did not make generated crimes easier: right person 5/10 vs 8/10 before (within noise for one run per crime). Rejections rose a little (3.4% to 5.9%). The Mayor was held twice for Bob's murders.
- Seed 2 did not break in one week: right person is 3/5, 2/5, 2/5 at the end of weeks 13-15 (week 12: 9/10). Either a slow slide since week 12 or the week 12 baseline was lucky or drifted; re-run week 12 code to tell ([#126](https://github.com/Soba101/whisperwick/issues/126), open).
- The week 12 code still solves seed 2 today (4/5 right), so the drop is real and comes from the week 12 to week 13 stretch, not from the PC or luck. Next: bisect that range ([#126](https://github.com/Soba101/whisperwick/issues/126), open).
- Bisect step 1 (week 13 merge c3fd849, seed 2, 10 runs in two batches): right person 5/10. That is close to weeks 13-15 (7/15) and below week 12 (13/15; p = 0.075), so the drop is already there at the week 13 merge. Next: 6bf30d5 (everyday items) ([#126](https://github.com/Soba101/whisperwick/issues/126), open).

## Seed 2 bisect paused (recorded 2026-11-01, #126)
- `6bf30d5` is 3/10 right (2/5 full runs, then 1/5 with an early-stop port). `ceb8d2a` is 3/5; its engine code matches week 12. Week 12 plus `ceb8d2a` is 16/20 versus 3/10 (two-sided Fisher p = 0.01469). The responsible change is still unidentified; these exploratory tests do not establish causation or rule out setup drift.
- Correction: two early-stop runs ended on arrests, Victor at elapsed minute 193 and Bob at 3,338. Wrong arrests also trigger the flag. Later releases and ClaimGap cannot be measured, so pooling stopped and full runs has that limit. Details and all comparisons: [Run Results](Run-Results#seed-2-bisect-steps-24-paused-recorded-2026-11-01-126).
- Donovan paused batches and shut down the PC. Keep the server watcher paused; do not start another batch until resumed. [#126](https://github.com/Soba101/whisperwick/issues/126) stays open.

## Seed 2: no drop once pooled by engine code (2026-11-05, #126)
- `870823d..6bf30d5` changes no engine code and not the default scenario. Pooled by engine code, the week 12 engine is 19/30 right and later code is 15/30 (Fisher p = 0.44). No drop is shown. The first 10 week 12 runs (9/10) were high against the other 20 runs of the same engine (10/20, p = 0.049). Correction to the lines above: the "drop" most likely came from a lucky first baseline, not from a commit.
- Right runs go with Hal leaving the Town Hall before noon (17/34 vs 2/26, p = 0.0006) and hearing Victor named early (24/34 vs 8/26, p = 0.004). 18 of 20 "nobody held" runs keep Hal in the hall all of day 1. Same pattern as seed 1 ([#100](https://github.com/Soba101/whisperwick/issues/100)). Correlation, not cause; Hal's own choice, not patched. Details: [Run Results](Run-Results#seed-2-analysis-of-the-saved-runs-no-new-runs-2026-11-05-126).
- Decision (2026-11-05): bisect stopped, [#126](https://github.com/Soba101/whisperwick/issues/126) closed. Seed 2 counts as about 50-60% right for any code. Saving the server setup with each run: [#128](https://github.com/Soba101/whisperwick/issues/128).

## Small models (2026-11-10 to 11-12, #129)
- A stricter reply form ties the target to the action (move takes an exit, talk takes a person). Rejected replies on the screen: 27B 5.1% to 2.9%, Qwen3.5-4B 12.0% to 3.3%. Merged (7b73336).
- Five small models passed or nearly passed the screen, then failed the 3-day games: 0 right in 10 runs (seeds 1-2, two runs each). Qwen3.5-4B, Gemma 4 E4B, Gemma 4 12B, Granite 4.2 8B, Ministral 3 8B. For comparison the 27B gets about 50-60% on seed 2 and most seed 1 runs (week 8: Victor 5/5 on seeds 1-5).
- The screen can reject a model but cannot pass one: Qwen 4B and Granite made 3-6x more mistakes in long games than on the screen.
- Gemma (both sizes) never used recall and never arrested anybody in 4 games. Ministral stayed reliable (2% rejected) and used recall a lot, but Hal arrested Alice in both games, late on day 4.
- Decision: the 27B stays. An 8 GB card (Dell 2080 Super) can run Gemma 4 E4B fast enough, but no small model solves the mystery. Idea for later: the 27B for Hal, a small model for the others (needs a plan and Donovan's OK). Details: [Run Results](Run-Results#small-model-screens-and-games-2026-11-10-to-11-12-129).
