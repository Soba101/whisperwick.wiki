# Directions: how far this can go (2026-10-17)

For the Gate 2 call (GO / PIVOT / STOP). Based on what weeks 6-9 measured, not on hopes.

## What it is good at, and what not
- **Strong:** villagers stay grounded (98-100% of beliefs cite real memories), the engine never lets a model change
  reality, every belief can be traced to who said or saw what, and villagers react sensibly when the player talks
  to them.
- **Weak:** long arcs (after an arrest the village loops for days, [#61](https://github.com/Soba101/whisperwick/issues/61)),
  stalling (Hal still for 20-48 h in some seeds), politeness close to being a pushover, and cost: a one-day game is
  ~370 model calls (~0.7M prompt tokens); one RTX 5090 serves about 1-4 games at once.
- So it is best in **short, bounded episodes with the player at the centre**, and worse the longer it runs alone.

## Three directions
**1. A minigame (closest to what exists).** A one-day mystery, 15-30 minutes, five villagers, one secret. Fits the
strengths: short, player-driven, ends before the loops. Can grow into a daily village (new seed each day) and other
scenarios (theft, missing person, scandal). Limits: each scenario is hand-written; many players need cloud models
(a model must pass the screen first, [#67](https://github.com/Soba101/whisperwick/issues/67)) or players' own API keys.

**2. An add-on to another game (most work, biggest payoff).** The valuable part is the "NPC brain" pattern: the
model proposes, code validates, each NPC keeps cited memories and its own beliefs. A Unity / Godot / Minecraft-style
game could send world state and get validated intents back for a few key NPCs. The engine and scheduler are already
generic; only the scenario, arrest actions and outcome reader are murder-specific. About 2 s per NPC decision, so a
handful of important characters, not crowds.

**3. Not a game (least extra work).**
- Interview and negotiation practice: question witnesses with secrets and personalities (police or HR
  investigations, sales, language learning). "Not a pushover" and "stays truthful" are exactly the checks needed.
- A test bench for AI agents: the five checks and the model screen measure whether a model invents facts, caves
  under pressure, stays consistent or acts on its own, in a seeded, repeatable world with traceable beliefs.
- Rumour and misinformation studies: watch a lie spread and trace who believed it and why (week 4).

## How far it scales
- More villagers: calls grow with talk; 10-20 villagers is slower but only scheduling work.
- Longer games: limited by the loops (behaviour), not by the code.
- More players: limited by GPUs or API spend (money, not a wall).

## Recommendation
Let Gate 2 decide between 1 and 3: The user plays the redesigned demo after the week 10 batch. If the one-day
mystery is fun, the minigame first (nearly built). If it still feels 50/50 as a game, interview practice or the agent
test bench, because grounded, checkable, traceable villagers are what those need most. The add-on later, once one of
those proves the brain works.
