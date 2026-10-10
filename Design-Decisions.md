# Design decisions

## Agents decide intentions; the world decides only what is physically possible
An agent never changes the world directly. It proposes an action as JSON; the world checks it and logs what happened, with witnesses.
**The world is physics, not a storyteller.** It never decides what anyone does, says or believes, and never pushes the plot.
It only does what reality does: you cannot take a knife from another room, the people in the room hear what you say,
and a given item changes hands. This is what keeps lies as lies: saying something does not make it true.

## Villagers think for themselves (week 4, revised)
- Each villager has a short **personality** (character, not plot), e.g. "Blunt and stubborn. Trusts what he sees with his own eyes far more than talk."
- Every 4 game hours and at bedtime, each villager **thinks**: who they suspect, of what, how sure, which of their memories make them think so, and how they feel about the people they have met.
- The code only **keeps the receipts**: every memory points to the event behind it, and a cited memory must be one the villager really has.
- Nobody is told the plot. A villager only knows the mayor is dead if it saw the body or was told.
- **Rejected approach:** suspicion scores, "this item points to Victor" and formulas that move beliefs. They made the villagers act out conclusions the code had already reached.

## Traceability without control
`whisperwick trace` follows the receipts: a belief cites a memory, the memory points to an event, and a talk event points to the speaker
and to what the speaker believed or had heard before. The chain ends at something seen first-hand, someone talking about themselves,
or "no source: made up". The code never decides the conclusion; it only shows where it came from.

## No director
There is no pacing director and no rule like "arrest when enough villagers agree". In week 5, Hal (the guard) decides whether and whom to arrest.
If the story stalls, that is a finding.

## Local models only
A 27B model on a local GPU (Ollama). No paid APIs. Runs are slow (about 1 s per call), so measurements must be planned.

## Determinism where it matters
The world is deterministic: the same seed and the same actions give the same world. It is checked with tests: replay, action legality, invariants, a golden snapshot and save/load.
Model output is not deterministic, which is why live runs are repeated and compared.
