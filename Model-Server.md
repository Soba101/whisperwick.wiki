# Model server

The villagers run on qwen3.8 27B on a PC with an RTX 5090, reached over Tailscale. The after-run judge (Kev) runs on the same GPU. **Only one of the two fits at a time.**

## llama-server (for runs and the web demo)
From the Ollama `lib\ollama\cuda_v13` folder, with it and its parent on PATH:
```
..\llama-server.exe --model <qwen blob> --host 0.0.0.0 --port 8080 -c 32768 -np 4 -ngl 99 --load-mode none --flash-attn auto --spec-type draft-mtp --spec-draft-n-max 4 -b 2048 -ub 2048
```
- `-b/-ub 2048`: ~14% faster calls. The draft model stays: without it, writing is ~40% slower.
- Tested and not helpful ([#59](https://github.com/Soba101/whisperwick/issues/59)): `--spec-draft-n-max 2` (within noise) and `--ctx-checkpoints 8 --checkpoint-min-step 256` (0 prompt tokens reused, because each prompt starts with the villager's name and belief).
- Prompt reuse does not work on this model: qwen3.8 is a hybrid model, and this build reuses a prompt only when the exact same prompt repeats, not a shared start (0 tokens reused even with one slot per villager, [#59](https://github.com/Soba101/whisperwick/issues/59)). `LLM_SLOTS=N` in .env gives each villager its own slot, for a future model where reuse works.
- **Run batches one at a time.** Two runs on one server are slower in total: ~4.2 s per call each vs 1.7 s alone. Prompt reading does not overlap.

## Kev (after-run judge)
Start it with its own Python, **never `uv run` or `uv sync`** in the Kev folder: they re-sync the lock file and put a CPU-only PyTorch back.
```
C:\Users\donov\kev\.venv\Scripts\python.exe -m kev.serve --run jaredpalmer/kev-4b --host 0.0.0.0 --port 8009 --device cuda
```
with `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`, `KEV_PREFIX_CACHE=0`, `KEV_CUDA_GRAPHS=0` (without these its memory grows into system RAM and it hangs, [#58](https://github.com/Soba101/whisperwick/issues/58)).
- The venv needs the CUDA build of PyTorch (2.8.0+cu128 works on the 5090).
- Before judging, check `/v1/models` says `"device": "cuda"`. On the CPU it is far too slow.

## Scheduled tasks (since 2026-10-15)
Both servers run as Windows scheduled tasks for user donov, from `C:\Users\donov\whisperwick-servers` (logs there too):
- "Whisperwick llama" (`llama.cmd`, the command above): starts at logon, restarts every minute on failure, no time limit.
- "Whisperwick Kev" (`kev.cmd`): started only by `start-kev.ps1`.
- Swap: `start-kev.ps1`, `start-llama.ps1`; stop both: `stop-all.ps1`. They run only while donov is logged on.
- Before this, servers started from an interactive session died when that session ended.

## Swap order
Runs on llama-server, then stop llama-server, start Kev, run `scripts/judge-runs.sh PREFIX`, stop Kev, start llama-server again. Restarting llama-server kicks out web demo players.

## Watching
`scripts/watch-server.sh` checks `/health` every minute from the Mac, logs each up/down change to `data/server-watch.log` and shows a notification. It does not restart anything.

## Measuring
Every run's sidecar records requests, tokens, latency and model errors by reason; `whisperwick eval` shows them in a Calls table.
