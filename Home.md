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

## Status (2026-10-10)
| Week | Focus | Result |
|---|---|---|
| 1 | Engine skeleton | Done: a seeded run replays identically |
| 2 | Vertical slice, local model | **Gate 1 PASS** ([#19](https://github.com/Soba101/whisperwick/issues/19)) |
| 3 | Player + real objects | Done: 3 player scripts give 3 different outcomes ([#18](https://github.com/Soba101/whisperwick/issues/18)) |
| 4 | Beliefs, rumours, trust | Done: a player's lie can be traced ([#29](https://github.com/Soba101/whisperwick/issues/29)) |
| 5 | Consequences and endings | Next |
| 6 | Evaluate + playable demo | Gate 2 |

Everything runs locally: a 27B model (qwen3.8:27b) served by Ollama on an RTX 5090. No paid APIs.
Code, plans and issues: [repository](https://github.com/Soba101/whisperwick), [board](https://github.com/users/Soba101/projects/10).
