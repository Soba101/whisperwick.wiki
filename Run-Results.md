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
