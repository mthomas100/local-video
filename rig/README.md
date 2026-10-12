# rig — a local model directs the film loop on this Mac (2026-09-23)

The goal: switch the internet off and watch a local agent coordinate with a local video model. This folder is that agent: a `pi` session on a local vision LLM
(DeepSeek V4 Flash Vision-Exp through llama-swap, or Qwen3.8-27B) that interviews, writes a
project file, renders it with LTX-2.5 through `stories/run-queue.sh`, reviews contact sheets,
and re-renders the scenes that missed, the way Claude Code did for the nine films of
2026-09-23 (`skills/film/SKILL.md`). The design notes are in
`docs/architecture.md`.

The one hard fact it is built around: the LLM and the renderer cannot share the GPU. A model
prompted beside a render slows the render 9x and never answers; a big model idle beside a
render is over the memory budget (measured 2026-09-22/23). So the loop alternates: the model
writes, a tool unloads the model and renders, the model is reloaded on its next reply, and
ds4's disk KV checkpoints (`~/.ds4/kv-disk`) make that reload a suffix prefill rather than a
full one. Measured numbers: [below](#measured-2026-09-23).

## Files

| file | what |
|---|---|
| `film-rig.ts` | the pi extension: tools `render_and_wait`, `review_scenes`, `redo_scenes`; guards (bash cannot start renders or touch model servers, while `ls`/`open`/`ffprobe`/`afplay` on `~/Videos/vidgen/...` work; an LLM call is held while any render process exists; compaction is cancelled during a render); context shaping (a contact sheet is shown once, then replaced by a note; reasoning from before the latest compaction is dropped); `/skill:studio` and `/skill:film` switch director mode on; `/rig` shows the preflight. Symlinked as `~/.pi/agent/extensions/film-rig.ts`. |
| `precheck.py` | model-free checks per scene from six sampled frames: black bars (uniform-black rows or columns, per frame), border, mask (also mid-clip), vignette, faces vs the people the scene names (macOS Vision), brightness, motion; cartoon statistics are reported but do not flag. Verdicts: `REDO` (hard: bars, border, mask, frozen, black), `LOOK` (soft), `OK`. `--transcribe` adds what the audio says (`transcribe.py`, Parakeet v3, GPU: the render tools call it while the model is unloaded). Cached per scene in `<film>/.precheck/`. |
| `transcribe.py` | Parakeet TDT 0.6B v3 on mlx-audio's venv: `{clip: text}` for a list of clips (English and 24 European languages). |
| `film-director.md` | the system prompt: the loop, the sheet checklist, the writing rules, the rules never to break. Also an agent definition for pi's subagent extension (`~/.pi/agent/agents/film-director.md`). |
| `film-pi.sh` | the launcher: `pi --offline`, this extension only, the prompt appended, the tool allowlist. |
| `audit/` | watching a film run live and judging it with numbers: `run-metrics.py`, `watch-pi.sh`, `sample-mem.sh`, `capture-upstream.sh` (see `audit/README.md`). |

The runner scripts gained two small things for the rig: `stories/story.sh` stops cleanly before
the next scene when `~/Videos/vidgen/<NAME>/stop-after` holds a scene number (exit 3), and
`stories/run-queue.sh` logs `PAUSED <name>` for that, `OK`/`FAILED` otherwise.

## Start it

    cd ~/repos/local-video
    rig/film-pi.sh                       # DeepSeek Vision Q2/Q4 (vision-q4-400k), alternation mode (recommended);
                                         # then type: /skill:studio <brief>   (or /film <brief>)
    rig/film-pi.sh -m qwen27-262k --resident  # Qwen 27B kept loaded beside 480p renders (experiment)
    rig/film-pi.sh -c                    # continue the last session (the film survives a restart:
                                         # everything is on disk; finished scenes are skipped)

## Or from any pi session: `/film`

    /film a lighthouse keeper who befriends a storm  # director mode on, brief sent, interview follows
    /film                                         # director mode on; then describe the film
    /film status                                  # GPU preflight, lifecycle, model, director on/off
    /film off                                     # leave director mode

Works natively with whatever model the session already has, as long as it can see images (the
command warns if it cannot; DeepSeek Flash Vision and Qwen 27B can). The extension is auto-loaded
from `~/.pi/agent/extensions/film-rig.ts`; `/film` appends `rig/film-director.md` to the system
prompt on every turn, remembers the choice in the session (so `pi -c` resumes in director mode),
and picks the model lifecycle from the model's provider: `local/*` is llama-swap (unload before a
render, reload on the next reply); `ds4/*` or `qwen/*` means the engine was started outside
llama-swap by a standalone launcher command, `model <target>`, so the render tool runs `model stop`
before a render and `model <target>` after it, and your next reply works. The launcher below only adds `--offline`, the tool allowlist and the
prompt up front; it is not required.

Do not start a standalone engine while running the rig through llama-swap: it serves on :8000
outside llama-swap, which the render tools refuse to work beside, and a launcher may rewrite pi's
catalog. `film-pi.sh` checks the catalog (and regenerates it when `FILM_RIG_CATALOG_GEN` names a
generator script) and refuses beside a stray server.

Then give it the brief in one message. It asks its interview questions once (length, size,
mode, style); answer briefly; then leave it alone. A 480p 8-scene film is about an hour, a
720p portrait 12-scene film about 3.5 hours, and the model sleeps through all of it.

Requirements, all local: llama-swap on `127.0.0.1:8090` (launchd `com.example.llama-swap`)
and its model config; a pi catalog (`~/.pi/agent/models.json`) with a `local` provider on
llama-swap listing `vision-500k`, `vision-q4-400k`, `qwen38` and the Qwen 27B rows with image input; `vidgen` and
the LTX-2.5 pack; `ffmpeg`; the engine venv's Python (numpy, Pillow) which `precheck.py`
re-execs into. Nothing contacts the network: pi runs with `--offline`, models load from disk.

## With the internet off

Nothing in the loop needs it. Check before unplugging: `curl -s 127.0.0.1:8090/running`
answers, `pi --list-models local` lists `local/vision-q4-400k`, and `vidgen --dry-run "x"` prints an
engine command. Hugging Face and npm are never contacted at run time.

## The GPU rules (the extension enforces them; know them anyway)

1. One render at a time. `pgrep -f "ltx-2-mlx generat[e]"` must be empty before anything
   starts. The tools refuse otherwise.
2. No LLM on the GPU during a render. In alternation mode the tool calls `GET /unload` and
   waits until `/running` is empty, no `ds4-server`/`llama-server` process exists and wired
   memory is under 40 GB (`FILM_RIG_WIRED_MAX_GB`). In resident mode it waits only for stray
   ds4 servers; Qwen stays loaded and nothing prompts it until the tool returns.
3. Never SIGKILL a model server (Metal memory can leak until reboot); the extension never
   kills anything, and bash `kill`/`pkill` are blocked for the agent.
4. Never poll a render with a model turn. The tool blocks the turn; the `context` hook holds
   any model call while a render process exists, even one started by someone else.
5. Same text + same seed = the same clip; a redo must change one of them.

## How the pieces talk

    pi (local/vision-q4-400k) ──tool call──▶ film-rig.ts ──GET /unload──▶ llama-swap (evicts ds4-server, ≤240 s)
                                                │ waits: /running empty, wired < 40 GB
                                                │ spawns detached: zsh stories/run-queue.sh <project>
                                                │ polls logs/queue.log for OK|FAILED|PAUSED <NAME>
                                                │ sheet.sh + precheck.py (CPU) + transcribe.py (GPU, model still unloaded)
    pi ◀──tool result: TEXT only────────────────┘
    pi ──next request──▶ llama-swap loads the DeepSeek model (13-17 s) ──▶ ds4-server restores the KV prefix from disk
    pi ──review_scenes──▶ sheets as images, shown once (the context hook replaces them after the reply)

Why text only (2026-09-24): ds4-server skips its disk KV cache for any request that carries an
image, and re-reads an image-bearing request from token 0 when its live cache mismatches at the
model's own first generated token. With the sheets inside the render result, every wake re-read
the whole context twice (about 21 min of a 114 min film run).

The "wake" is nothing but pi's next request. No cron, no watcher, no second process: the tool
blocks inside the turn, so no model call can happen until it returns.

## Modes

- `alternate` (default): the model is unloaded for every render. Costs one load plus a suffix
  prefill per render (numbers below). Works with any model, including DeepSeek.
- `resident` (`--resident`, `FILM_RIG_MODE=resident`): the model stays loaded. Only fits
  `qwen27-262k` (measured as the old 131K `qwen27` row) beside 480p renders (about 35 + 28-35 GB of the 107.5 GB budget); DeepSeek resident
  is over budget. The blocking tool is the only thing preventing a prompt mid-render.

## Known limits

- Semantic judgment is the weak spot, not pixels: on the first hands-off film DeepSeek Vision
  passed a Giza pyramid for the Transamerica Pyramid and Big Ben for Coit Tower until the tools
  printed what each row was asked to show and the prompt named look-alikes as misses; after that
  it found and fixed all three on its own. Describe famous landmarks physically
  in the scene text from the start.

- The cartoon heuristic in `precheck.py` does not work; animation drift is judged from the sheet.
- Face counting counts every face Vision sees, extras included; the `faces>named` flag needs
  the scene to name its people the way the skill prescribes.
- `redo_scenes` finishes when `redo.sh` exits; it does not write `queue.log`. It renders only the
  named scenes (`ONLY=`), refuses a scene whose text and seed match its last take, and allows
  three takes per scene.
- The pi compaction reserve for this repo is in `.pi/settings.json` (8192, keep 16000); pi reads
  it only for a trusted project, so `film-pi.sh` passes `--approve` (a normal session asks once).
- Local models sometimes call `bash` for things the tools do; the guard blocks the dangerous
  ones and the reason text tells the model which tool to use instead.

## Measured (2026-09-23)

M5 Max, 128 GB, macOS 27 (Metal working-set budget about 107.5 GiB); llama-swap on `127.0.0.1:8090`; DeepSeek V4
Flash Vision through ds4-server with disk KV checkpoints; Qwen3.8-27B through llama-server; LTX-2.5 int8, fast mode.

| experiment | result |
|---|---|
| wake cost, DeepSeek Vision, 30k-token pi context | cold load 23 s; `GET /unload` returned in 2 s and wired memory fell from 92.8 to 4.8 GB in 4 s; the next message reloaded in 9 s and answered **13 s** after sending, the whole prefix restored from the disk checkpoint |
| Qwen 27B resident beside a 480p 15 s render | nothing loaded: 158.5 s; Qwen loaded and idle: 154.4 s (no penalty); Qwen prompted 45 s into the render: 166.9 s (+5%), and Qwen itself ran at about 2.5 tok/s instead of about 30 |
| tool smoke test through pi (two 5 s scenes at 480p) | four sleep/wake cycles: each unload 1.2-1.5 s, each reload 16-17 s to healthy, the first request after a wake 34-50 s (load plus a 10-15k-token prefill with an image) |
| the first hands-off film (12 x 15 s, 720p portrait) | 541-553 s per scene on a clean GPU against 936-1098 s beside a stray 90 GB server; 11 model requests, two sleep/wake cycles of 21-22 s, no compaction; after the review fixes it found and redid the three landmark misses on its own |

So alternation is the default (a 13 s wake against 30-60 minutes of rendering), and resident mode is viable only for
Qwen at 480p, with the blocking tool making a mid-render prompt impossible.
