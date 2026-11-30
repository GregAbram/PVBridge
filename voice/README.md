# pvbridge voice: talk to a live ParaView

Ask in plain speech ("slice the plume at x 200", "streamlines from that line",
"bake it as fire smoke"), and a language model changes the running ParaView.
The new geometry goes from ParaView through the DataManager to every app
following the state: PVAR on the headset, the Unity examples on a desktop.

Standard-library Python (3.9+), plus Whisper for speech. ParaView must be
running with pvbridge started (see `../HANDOFF.md`) and the DMLink plugin. For
how this fits into the whole system, see `OVERVIEW.md` in the DataManager
repository; the design is in `../SPEC-pvlink-voice.md`.

```
 headset (PVAR: hold X)  --WAV-->  nli_server.py :9030  --HTTP-->  LLM (models.json)
 or talk.py (Mac mic)    --text->    Whisper, nli.py       <-tool calls: run_paraview(code)
                         <-reply+WAV-                  --pvbridge :9020-->  ParaView GUI
                                                                             + DMLink --> dm
```

## Files

| File | What it is |
|---|---|
| `nli_server.py` | The voice service (port 9030): speech or text in, reply and spoken WAV out. Used by PVAR's hold-to-talk and by `talk.py --server`. |
| `nli.py` | The natural-language interface: a snapshot of ParaView, the model call, tool calls, a snapshot again. Each request is one labelled step on ParaView's undo stack. Also a typed console (`nli.py -m <model>`). |
| `pvagent.py` | The tool loop and model backends: Anthropic, any OpenAI-compatible server, and `reference` (no model, for the tests). The model has one tool, `run_paraview(code, screenshot)`. Loads `~/.pvbridge/keys.env`. |
| `pvlink.py` | The `pvl_*` helpers the model calls inside ParaView: show, hide, colour, create, derive, streamlines, set, rename, animate and sweep, items and describe, save, bake and bake status, undo, find data. Sent into ParaView whenever they change. |
| `system_prompt_pvlink.md` | What the model is told: how to work with the helpers, when to ask (for example which object seeds streamlines), how to reply (short, spoken). Reread on every request, so edits apply at once. |
| `filters.md` | Notes on ParaView filters and plugins (such as the Molar Point Sampler) for the prompt. |
| `models.json` | Named models. `sn-gptoss120` (gpt-oss-120b on TACC's Sagebrush endpoint, `SAMBANOVA_API_KEY`) is the default; others are there to compare. |
| `bake.py` | The bake, run by `pvl_bake` in a background `pvbatch`: every time step of the saved state written to the DataManager as a project `GDA/<name>` and state `GDA-<name>`, each confirmed with `dm_probe`. |
| `remote-ls6.json` | A `--config` for ParaView on a TACC ls6 node: the ParaView-side paths there. |
| `talk.py` | A Mac's microphone and speaker instead of the headset's: hands-free with a trigger word, or push-to-talk. |
| `listen.py`, `stt_whisper.py` | Microphone capture with voice-activity detection, and the local Whisper worker. |
| `pvvoice.py`, `system_prompt.md`, `run_tests.py`, `tests/`, `results/` | The first voice front end and its model-comparison tests (below). |

## Keys

`~/.pvbridge/keys.env` (mode 600), never in the repository:
- `PVBRIDGE_TOKEN`: pvbridge's token (ParaView side).
- `NLI_TOKEN`: the voice service's token. It's created on first start if
  missing; PVAR's `pvar_voice.json` and `talk.py` use it.
- `SAMBANOVA_API_KEY` (TACC's endpoint), or `ANTHROPIC_API_KEY` for Claude
  models.

## Running the voice service

With ParaView, pvbridge and a DataManager on this machine:

```bash
~/pvbridge/voice/nli_server.py -m sn-gptoss120 --dm <dm host>
```

- `--dm host[:port]`: the DataManager that DMLink writes to, as ParaView's
  machine sees it.
- `--listen` (default `0.0.0.0:9030`).
- `--stt local` (Whisper `base.en` by default, `--stt-model small.en` for
  better accuracy) or `--stt http://host:port/v1` for a Whisper server, such
  as one on a GPU.
- `--voice` for the spoken replies (macOS `say`).

**ParaView on another machine**, for example a TACC compute node (the whole
setup, with the node's dm and the tunnel, is in `../TACC.md`):
- point `PVBRIDGE_URL` at its pvbridge, through a tunnel;
- pass `--config remote-ls6.json` so the helpers use that machine's paths
  (pvbatch, `bake.py`, `dm_probe`, the DMLink plugin, data folders);
- pass `--dm 127.0.0.1:9010` for the node's own dm.

```bash
PVBRIDGE_URL=http://127.0.0.1:9120 ~/pvbridge/voice/nli_server.py -m sn-gptoss120 \
    --dm 127.0.0.1:9010 --config remote-ls6.json
```

**Endpoints** (all need `Authorization: Bearer <NLI_TOKEN>`):

| Endpoint | What it does |
|---|---|
| `POST /ask` | A request: JSON text, or a WAV body. Returns `heard`, `reply` and `pending_question`, plus `audio_url` when speech was asked for. |
| `GET /audio/<id>.wav` | The spoken reply. |
| `GET /progress/<request_id>` | Thinking, running or done, with the current step. |
| `POST /cancel` | Stop after the current step. |
| `GET /vocabulary` | Object and variable names, as Whisper hints. |
| `POST /reset` | Forget the conversation; ParaView is untouched. |
| `GET /status` | The model, the DataManager, and whether it's busy. |

Saying "cancel" discards an utterance, and "new conversation" clears the
model's memory.

## Front ends

- **The headset:** PVAR's hold-**X** (see PVAR's README). It reads
  `pvar_voice.json` (service URL, `NLI_TOKEN`, button) from its files folder.
  Audio goes to the service, and the reply shows in the view and is spoken.
- **The Mac:** with the service running, `talk.py --server` listens all the
  time and sends what follows the trigger word "please" ("please, show the
  slice"). Saying just "please" opens the next sentence. `--ptt` switches to
  push-to-talk with Enter. `--mic` picks the input device (0: the built-in
  microphone), and `--debug` shows what Whisper heard and ignored.
- **Typed:** `nli.py -m sn-gptoss120`.

## Bakes

"Bake it as fire smoke" runs `pvl_bake("fire smoke")`. It saves the ParaView
state to `vis_dir`, then a background `pvbatch bake.py` steps through every
time step and writes each to the DataManager. `pvl_bake_status` reports
progress, and the log is `<vis_dir>/<name>.bake.log`. The result is a project
and state of its own, which any app can play at full speed. A cache only holds
the time steps that have been shown, so to keep a whole bake somewhere else,
copy its project folder and `.states/GDA-<name>.json` into that store.

## Comparing models (the first front end)

`pvvoice.py`, `system_prompt.md` and the tests come from the first,
push-to-talk version, and are still useful for comparing models:

```bash
~/pvbridge/voice/run_tests.py -m reference          # should be all PASS: proves the cases
~/pvbridge/voice/run_tests.py -m opus -m sn-gptoss120
~/pvbridge/voice/run_tests.py --report              # table of all saved runs
```

**The tests take over ParaView**: before every case they delete the pipeline,
colour maps and animation tracks, and load the case's data. Your state is
saved first to `~/.pvbridge/testout/backup-<time>.pvsm`. The 37 cases cover
basic properties, colour maps, filters, camera, animation, questions about the
data, and two-turn conversations.

## Known limits

- ParaView's own errors and warnings (Output Messages) aren't reported back to
  the model.
- The prompt asks the model to confirm before deleting, loading data or slow
  operations. That's a prompt rule, not enforced in code.
- Spoken replies use macOS `say`, so the service runs on a Mac.
  `../HANDOFF-windows.md` covers moving it to Windows, with GPU Whisper.
