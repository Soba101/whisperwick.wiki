# Whisperwick wiki

A village where every villager is a language-model agent with its own personality, memories and convictions.
Each villager works out for itself what is going on. The world is physics, not a storyteller:
it only decides what is possible and who sees or hears what. It never decides what anyone does, says or believes.

The question: **can a player's actions change an emergent story, while the story stays coherent
and every belief stays traceable to where it came from?**

## Pages
- [[Findings]]: everything learned so far, by week, with links to the issues.
- [[Run Results]]: the numbers from every live run.
- [[Design Decisions]]: the choices that shaped the project, and why.
- [[Open Questions]]: what is still unsolved.
- [[Directions]]: how far this can go (minigame, add-on, other uses), for the Gate 2 call.

## Status (2026-10-17)
| Week | Focus | Result |
|---|---|---|
| 1 | Engine skeleton | Done: a seeded run replays identically |
| 2 | Vertical slice, local model | **Gate 1 PASS** ([#19](https://github.com/Soba101/whisperwick/issues/19)) |
| 3 | Player + real objects | Done: 3 player scripts give 3 different outcomes ([#18](https://github.com/Soba101/whisperwick/issues/18)) |
| 4 | Beliefs, rumours, trust | Done: a player's lie can be traced ([#29](https://github.com/Soba101/whisperwick/issues/29)) |
| 5 | Consequences and endings | Done: the world records arrests and outcomes |
| 6 | Evaluate + playable demo | Done: villager memory, `eval`, `judge`, terminal and web demo, `replay` page |
| 7 | Why villagers fail | Done 2026-10-15: five checks measured ([#61](https://github.com/Soba101/whisperwick/issues/61), [#62](https://github.com/Soba101/whisperwick/issues/62)) |
| 8 | Behaviour + speed | Done 2026-10-16: evidence heading kept, right person 8/10 ([#66](https://github.com/Soba101/whisperwick/issues/66)); speed items dropped |
| 9 | Model screen + group turns | Done 2026-10-17: screen works ([#67](https://github.com/Soba101/whisperwick/issues/67)); group turns ([#68](https://github.com/Soba101/whisperwick/issues/68)) and vLLM ([#64](https://github.com/Soba101/whisperwick/issues/64)) not kept |
| 10 | Player effect + Gate 2 | In progress: player scripts on seeds 1-5, then the user plays the web demo |
| 11 | Recall search | Next ([#71](https://github.com/Soba101/whisperwick/issues/71)) |
| later | Gate 2 | GO (front-end) / PIVOT / STOP, once the villagers work |

Everything runs locally: a 27B model (qwen3.8:27b) served by llama-server on an RTX 5090. No paid APIs.
Code, plans and issues: [repository](https://github.com/Soba101/whisperwick), [board](https://github.com/users/Soba101/projects/10).
