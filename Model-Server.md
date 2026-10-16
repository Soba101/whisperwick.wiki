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
%USERPROFILE%\kev\.venv\Scripts\python.exe -m kev.serve --run jaredpalmer/kev-4b --host 0.0.0.0 --port 8009 --device cuda
```
with `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`, `KEV_PREFIX_CACHE=0`, `KEV_CUDA_GRAPHS=0` (without these its memory grows into system RAM and it hangs, [#58](https://github.com/Soba101/whisperwick/issues/58)).
- The venv needs the CUDA build of PyTorch (2.8.0+cu128 works on the 5090).
- Before judging, check `/v1/models` says `"device": "cuda"`. On the CPU it is far too slow.

## Scheduled tasks (since 2026-10-15)
Both servers run as Windows scheduled tasks for the PC's user, from `%USERPROFILE%\whisperwick-servers` (logs there too):
- "Whisperwick llama" (`llama.cmd`, the command above): starts at logon, restarts every minute on failure, no time limit.
- "Whisperwick Kev" (`kev.cmd`): started only by `start-kev.ps1`.
- Swap: `start-kev.ps1`, `start-llama.ps1`; stop both: `stop-all.ps1`. They run only while that user is logged on.
- Before this, servers started from an interactive session died when that session ended.

## Connecting from the Mac
- The PC is on Tailscale. The Mac logs in over SSH with a key (no password), as the PC's user.
  The address is in the private notes, not here.
- Swap servers with one SSH command each, for example
  `ssh <user>@<pc> "powershell -NoProfile -ExecutionPolicy Bypass -File %USERPROFILE%\whisperwick-servers\start-kev.ps1"`.
  `start-llama.ps1` and `stop-all.ps1` work the same way. Each waits until its server answers.
- Check a server from the Mac: `curl http://<pc>:8080/health` (llama-server), `curl http://<pc>:8009/v1/models` (Kev).

## Keeping it up (what went wrong before, and what stops it now)
| Problem seen | Cause | What prevents it now |
|---|---|---|
| Servers died mid-batch | They were started from an interactive session; ending that session killed them | Scheduled tasks; "Whisperwick llama" restarts every minute on failure |
| Asked the PC's own coding session to start a server; nothing happened and it did not say so | Its permission check blocks servers on 0.0.0.0, and its replies often do not reach the Mac | Start and swap over SSH with the scripts; never wait on that session's reply, watch the port instead |
| Kev hung, or crawled on the CPU | Memory grew into system RAM without the three env vars; `uv sync` put CPU PyTorch back | `kev.cmd` sets the env vars and uses Kev's own Python; check `"device": "cuda"` |
| Prompts failed with HTTP 400 | Lone surrogate characters in model replies | Replaced in the model client (9517142) |
| Two batches at once were slower | Prompt reading does not overlap on one GPU | Batches run one at a time |
| Server stopped at 02:43 on 2026-10-16 and did not come back | Its task runs in a visible cmd window; closing that window ends llama-server, and a closed window does not count as a failure, so the task does not restart it | Never close the llama-server cmd window on the PC. Restart over SSH with `start-llama.ps1` |
| An outage stopped a batch | Server down while runs kept calling | `scripts/watch-server.sh` notifies; batch scripts skip finished runs, so a rerun picks up where it stopped |
- The PC must stay logged in as that user (tasks run only then) and never sleep (checked 2026-10-15: sleep and hibernate are off on mains power).
- Creating or changing scheduled tasks needs the user.

## Swap order
Runs on llama-server, then stop llama-server, start Kev, run `scripts/judge-runs.sh PREFIX`, stop Kev, start llama-server again. Restarting llama-server kicks out web demo players.

## Watching
`scripts/watch-server.sh` checks `/health` every minute from the Mac, logs each up/down change to `data/server-watch.log` and shows a notification. Since 2026-10-16 it also restarts llama-server (over SSH, `start-llama.ps1`) after 3 minutes down, at most once per 15 minutes, and never while the Kev task is running. While `data/server-watch.pause` exists it only watches (used when another model is tested on the same port). Batch scripts wait for the server before each run (`scripts/wait-server.sh`).

## Other models
Qwen3.6-35B-A3B (Q4_K_M, 22.4 GB on the GPU) is on the PC in `D:\models\qwen3.6-35b-a3b`, with `llama-moe.cmd` to start it on port 8080 (not a scheduled task). Tested in week 8, not adopted ([#63](https://github.com/Soba101/whisperwick/issues/63)).

## Screening a model (week 9)
`whisperwick screen run TURNS.json --out FILE` asks a model at saved turns, ~10-15 minutes ([#67](https://github.com/Soba101/whisperwick/issues/67)).
The PC can run it itself: `%USERPROFILE%\whisperwick-screen\repo` (a copy of the repo with the source runs).
Over SSH, uv needs `set UV_PYTHON_INSTALL_DIR=%USERPROFILE%\whisperwick-screen\py` (its usual Python folder cannot be read over SSH).
Use `http://127.0.0.1:8080/v1` there, never `localhost`: Windows tries IPv6 first and each call waits ~2 s.
For another model on port 8080: `touch data/server-watch.pause` on the Mac first, start it in an SSH session that stays open, and run start-llama.ps1 and remove the pause file after.

## vLLM in Docker (tested week 9, not used)
Docker Desktop runs on WSL2 (SVM Mode must be on in the BIOS; WSL 2.7.14 from Microsoft's GitHub). Docker data: `D:\DockerData`.
Container `ww-vllm` (stopped): `vllm/vllm-openai:v0.30.0`, model `D:\models\qwen3.8-27b-awq`, port 8080, served as `qwen3.8:27b`, `--max-num-seqs 32`.
Start: pause file on the Mac, stop the llama task, `docker start ww-vllm` (~8 min to load). Back: `docker stop ww-vllm`, start-llama.ps1.
`docker pull` does not work over SSH (Docker's credential helper needs the desktop login); pull at the PC. Results: [#64](https://github.com/Soba101/whisperwick/issues/64).

## Measuring
Every run's sidecar records requests, tokens, latency and model errors by reason; `whisperwick eval` shows them in a Calls table.
