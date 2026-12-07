# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A kit for the M5Stack StackChan (K151, ESP32-S3 / CoreS3, 16 MB flash) that removes the Chinese cloud services and lets the user pick the AI. Almost nothing here is a full source tree: it is **patches and overrides on top of pinned upstreams**, plus a web flasher. There are no unit tests, linters or package manifests; "testing" means building and running on the robot.

Two modes, chosen at firmware build time:

- **On-device** (the default, and what the published web flasher ships): the robot calls the LLM, speech-to-text and TTS APIs itself over Wi-Fi. Enabled by `CONFIG_KIT_LOCAL_AGENT=y`. Settings live in the robot's NVS (namespace `kit`) and are written over USB by the web flasher.
- **Server**: `./firmware/build.sh <server-ip>` points the robot at a patched `xiaozhi-esp32-server` running in Docker (`server/`).

## Layout and how the pieces connect

- `firmware/build.sh`: inside `espressif/idf:v5.5.4` (Docker), clones `m5stack/StackChan` at a pinned commit, applies `stackchan-kit.patch` (paths relative to the StackChan repo root, `firmware/main/...`), runs `fetch_repos.py`, applies `xiaozhi-kit.patch` to the fetched `xiaozhi-esp32` (paths `main/...`), runs `idf.py reconfigure`, patches the managed components `78__esp-ml307` (`esp-ml307-kit.patch`) and `78__esp-wifi-connect` (`esp-wifi-connect-kit.patch`, which keeps the last scan and disconnect reason for `test_wifi`), then builds. Output goes to `firmware/out/` (git-ignored, as are all `*.bin`). The checkout lives only inside the container, so changing firmware code means reproducing those steps in a working copy, editing, and regenerating the relevant patch with `git diff`.
- Key firmware files added by the patches:
  - `main/protocols/local_agent_protocol.cc` (xiaozhi patch): the on-device agent: VAD and utterance handling, Ogg Opus upload to STT, the chat-completions call with tools, and 24 kHz PCM TTS playback.
  - `main/protocols/kit_api.cc`: the OpenAI-style HTTP calls (chat, transcription, streamed speech) and `kit_api::LoadSettings()`, shared by the agent and by the flasher's test commands.
  - `firmware/main/hal/kit_serial_config.cpp` (StackChan patch): the USB settings protocol.
  - `firmware/main/hal/hal_mcp.cpp`: robot tools the model can call (`self.robot.*`; the patch adds LED effects and head animations to upstream's).
- `web/flasher/` (`index.html`, `app.js`, vendored `esptool-js-0.7.0.js`): a static page using Web Serial. It flashes with esptool-js, then switches to the firmware's line protocol for settings. It loads `firmware/manifest.json` and the `.bin` files from next to itself.
- `.github/workflows/flasher.yml`: on push to `main` touching `firmware/`, `web/flasher/` or the workflow, it builds on-device firmware, writes `manifest.json` + `SHA256SUMS`, and deploys to GitHub Pages (magnuspihl.github.io/StackChan).
- `server/`: `Dockerfile` on top of `xiaozhi-esp32-server` pinned **by digest**. `overrides/*.py` are whole-file replacements of upstream files. `patches/apply_kit_patches.py` does exact-string replacements that **fail the build** if upstream text no longer matches; keep that property when adding patches. Config template: `config/config.example.yaml` → `server/data/.config.yaml` (git-ignored, holds API keys).
- `speech/`: optional local STT/TTS (speaches on :8000, and `roest-tts/` for the Danish voice on :8881), selected with `COMPOSE_PROFILES` in `speech/.env`. The flasher's "My own speech server" presets in `app.js` (`SPEECH_PRESETS`) must match the model names and ports here.
- `docs/privacy-audit.md`: what stock vs. kit traffic was measured to contact.

## Invariants that span files

- **Flash addresses** (bootloader `0x0`, partition table `0x8000`, otadata `0xd000`, app `0x20000`, assets `0xa00000`) appear in both `firmware/flash.sh` and the manifest in `flasher.yml`. NVS at `0x9000` is deliberately never written, so Wi-Fi and kit settings survive reflashing.
- **Settings keys**: `kKeys[]` in `kit_serial_config.cpp`, `kit_api::LoadSettings()`, and `PLAIN_KEYS`/`SECRET_KEYS` in `app.js` must agree. Secret keys (`*_key`) are never sent back; `info` only reports whether each is set.
- The TTS endpoint must return raw 24 kHz 16-bit mono PCM for `response_format: "pcm"` (OpenAI-style). The exception is Google: when the STT or TTS base URL contains `generativelanguage.googleapis.com`, `kit_api::Transcribe` and `StreamSpeech` use Gemini's Interactions API (`POST /interactions`, `x-goog-api-key`). Hearing sends the recording inline as base64, and the result is rewritten as `{"text": ...}` so callers don't change. The voice is streamed `audio/l16` at 24 kHz, base64 inside JSON events, and `JsonObjectStream` picks the events out whatever the framing.
- The firmware sends `max_tokens` in its chat requests (`local_agent_protocol.cc`, and the LLM test in `kit_serial_config.cpp`). Newer OpenAI models reject that with `unsupported_parameter` and ask for `max_completion_tokens`; `gpt-4.1-mini` accepts it.
- **Claude uses its own API.** When the LLM base URL contains `anthropic.com`, the agent (`ChatClaude`) and the LLM test call `POST /messages` via `kit_api::CreateMessage` (`x-api-key`, `anthropic-version: 2026-10-21`, effort `low`, a server-side fallback on models that have one) instead of `/chat/completions`. The history then holds Claude-format messages. Thinking blocks are passed back unchanged within a turn but stripped once the turn is finished, because the history is later trimmed and its photos replaced, and Claude rejects thinking blocks whose earlier history was edited. Keep that invariant if you change how history is stored.

## The USB settings protocol (talking to the robot directly)

The robot shows up as USB VID `0x303A` (Espressif), "USB JTAG/serial debug unit"; on this Windows laptop it has been `COM3`. With kit firmware running, send one line at 115200 baud: `KIT {"cmd":"info","id":1}`. It answers with a line `KIT-REPLY {"ok":true,...,"id":1}` among normal ESP log output. Other commands: `set` (`values`; `""` resets a key to default), `wifi`, `test_wifi` (needs talk mode, where Wi-Fi runs), `boot_ai`, `test_llm`/`test_stt`/`test_tts`/`voices` (with unsaved `values`), `reboot` (also clears the home button's "go to the menu" note, which otherwise wins over `boot_ai` and lands every restart on M5's first-time setup screen, without Wi-Fi). The full spec is in the header comment of `kit_serial_config.cpp`.

- Opening the port can **reset the chip** (on the ESP32-S3 USB port, RTS on with DTR off means reset). `app.js` drops RTS first, then DTR. After a reset the firmware needs a few seconds before it answers, so retry `info` (the flasher waits up to 30 s).
- Only one program can hold the port. Close the flasher tab, or disconnect it there, before using the port from a script, and the other way round.
- PowerShell without extra installs works: `System.IO.Ports.SerialPort` with `DtrEnable`/`RtsEnable` false, `NewLine="\n"`, then write the `KIT` line and read lines until `KIT-REPLY`.
- Don't echo secrets you set with `set`.

## Commands

Build (needs Docker and bash; ~10 min the first time):

```sh
./firmware/build.sh                # on-device firmware
./firmware/build.sh 192.168.1.50   # server-mode firmware for that server IP
```

Flash from the command line (needs esptool 5+, `pipx install esptool`; it is not installed on this laptop yet). The first run saves and verifies a 16 MB factory backup to `firmware/out/factory-backup-*.bin`:

```sh
./firmware/flash.sh COM3           # default port is /dev/ttyACM0
esptool --chip esp32s3 --port COM3 write-flash 0 firmware/out/factory-backup-<date>.bin   # restore
```

Web flasher locally: Web Serial needs a secure context, so serve over `localhost`. Copy `web/flasher/*` plus a `firmware/` folder holding the built `.bin` files and a `manifest.json` (build it the way `flasher.yml` does). Use Chrome or Edge.

Server and speech:

```sh
cd server && docker compose up -d --build     # rebuild after editing overrides/ or patches/
docker compose restart xiaozhi                 # after editing data/.config.yaml or kit-prompt.txt
cd speech && cp .env.example .env && docker compose up -d   # set COMPOSE_PROFILES=danish|english|danish,english
```

## Conventions

- Commit subjects are `Area: what changed` (e.g. `Flasher: ...`, `On-device: ...`, `Speech server: ...`, `README: ...`).
- User-facing text (README, flasher page, firmware messages) is plain, short-sentence English. Keep that tone.
- Upstream pins (StackChan commit and IDF image in `build.sh`, server image digest in `server/Dockerfile`) are deliberate. Bumping one means re-checking that every patch still applies.
