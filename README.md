# Tenmag Umbrel Store

A community app store for [UmbrelOS](https://umbrel.com/) with fifty apps:

**AI generation**
- **ComfyUI** — node-based interface for Stable Diffusion, image and video generation (`tenmag-comfyui`)
- **ACE-Step** — music generation from text prompts (`tenmag-acestep`)
- **Voicebox** — local voice cloning, voice design and video dubbing (VoiceStudio, `tenmag-voicebox`)
- **Mirli (Soundbox)** — local AI audio studio: SFX, music, TTS and voice cloning (`tenmag-mirli`)
- **YuE** — open-source full-song music generation with vocals, a local Suno.ai (`tenmag-yue`)
- **UVR5 UI** — AI vocal/instrument stem separation (Ultimate Vocal Remover 5), GPU (`tenmag-uvr5`)
- **FreeField** — open-source "Higgsfield" on ComfyUI: 120 image/video AI apps, all open weights (`tenmag-freefield`)
- **Open Notebook** — privacy-first alternative to Google NotebookLM (`tenmag-open-notebook`)
- **Blender Agent** — AI agent that controls Blender via MCP, chat API and web UI (`tenmag-blender-agent`)
- **TRELLIS** — local 3D model generation from text and images (Microsoft, MIT) (`tenmag-trellis`)
- **Kokoro TTS** — tiny high-quality text-to-speech for narration & voiceover (`tenmag-kokoro`)
- **Dify** — visual LLM app platform to build AI workflows, agents & chatbots (`tenmag-dify`)
- **Ollama** — run large language models locally, OpenAI-compatible API (`tenmag-ollama`)
- **Open WebUI** — your private ChatGPT, web chat UI for local LLMs (`tenmag-open-webui`)
- **llama.cpp** — fast local LLM server built for NVIDIA Pascal (sm_61, CUDA 12.6), MMQ kernels & multi-GPU layer split (`tenmag-llama-cpp`)

**Productivity & knowledge**
- **Yuvomi** — self-hosted family planner: tasks, calendar, budget, meals (`tenmag-yuvomi`)
- **Jotty** — lightweight notes and checklists with server-side encryption (`tenmag-jotty`)
- **NoteDiscovery** — privacy-focused technical notes with LaTeX, Mermaid and code highlighting (`tenmag-notediscovery`)
- **Tududi** — task, project and notes manager with a calm interface (`tenmag-tududi`)
- **Synaptane** — team "second brain" stored in Git with semantic search and MCP (`tenmag-synaptane`)
- **DocsGPT** — AI chat with your documentation and knowledge base (`tenmag-docsgpt`)
- **Actual Budget** — private envelope budgeting and finance tracking (`tenmag-actual`)
- **BookStack** — self-hosted wiki and documentation platform for home (`tenmag-bookstack`)
- **Tesserae** — self-hosted e-ink dashboard server (weather, calendar, tasks) (`tenmag-tesserae`)

**Services & tools**
- **SearXNG** — private metasearch engine (`tenmag-searxng`)
- **n8n** — workflow automation (`tenmag-n8n`)
- **Vaultwarden** — Bitwarden-compatible password server (`tenmag-vaultwarden`)
- **OpenList** — cloud storage hub, one web UI for all your clouds (`tenmag-openlist`)
- **Yandex.Disk Sync** — Dockerized Yandex.Disk CLI client for background sync (`tenmag-yandex-disk`)

**Media & dubbing**
- **Anime Dub Manager** — server-side dubbing/fandub studio with an AI agent and mobile control (`tenmag-anime-dub-manager`)
- **Navidrome** — your personal Spotify, open-source Subsonic-compatible music server (`tenmag-navidrome`)
- **Faster-Whisper** — fast audio/video transcription with subtitle generation (`tenmag-whisper`)

**Photo & video**
- **ArcReel** — turn scripts and text into editable short videos (`tenmag-arcreel`)
- **Synkinema** — local-first multi-track video editor for people and AI agents (`tenmag-synkinema`)
- **FFmpegLab** — browser-based FFmpeg video editor with 30+ operations (`tenmag-ffmpeglab`)
- **PhotoPrism** — AI-powered self-hosted photo library with a read-only MCP server (`tenmag-photoprism`)
- **FFmpeg Agent** — media processing (transcode/probe/extract) via MCP & REST for AI agents (`tenmag-ffmpeg-agent`)

**Gaming**
- **GameVault** — self-hosted "Steam" for DRM-free games (`tenmag-gamevault`)
- **Questarr** — automated game library & download manager for -arr users (`tenmag-questarr`)
- **RomM** — self-hosted ROM manager and in-browser retro game player (`tenmag-romm`)
- **RetroAssembly** — personal retro game "cabinet" in your browser (`tenmag-retroassembly`)
- **RetroArch Web** — RetroArch emulator in the browser with pre-loaded classic games (`tenmag-retroarch-web`)
- **EmulatorJS** — in-browser retro emulation frontend for many classic consoles (`tenmag-emulatorjs`)
- **Selkies** — low-latency accelerated web remote desktop streamed to a browser (`tenmag-selkies`)
- **Godot Web Editor** — official Godot 4 game engine editor, right in your browser (`tenmag-godot`)
- **RenPlay** — self-hosted Ren'Py visual-novel player with saves on your server (`tenmag-renplay`)
- **Flamenco Render Farm** — Blender render-farm manager with web dashboard, GPU rendering (`tenmag-flamenco`)
- **mvix** — play RPG Maker MV / MZ games in your browser (`tenmag-mvix`)
- **AIFStudio** — play & author interactive fiction (Z-machine/Glulx/TADS) with AI help (`tenmag-aifstudio`)
- **Local-VTT** — tabletop battle-map projection & dual-screen VTT for TV/projector (`tenmag-local-vtt`)

## Structure

```
umbral-store/
├── umbrel-app-store.yml   ← store manifest (id: tenmag, name: Tenmag Umbral Store)
├── tenmag-comfyui/          ← ComfyUI app (port 8188, GPU)
├── tenmag-acestep/          ← ACE-Step app (port 7860, GPU)
├── tenmag-voicebox/         ← Voicebox app (port 3900, GPU)
├── tenmag-mirli/            ← Mirli (Soundbox) app (port 17494, GPU)
├── tenmag-freefield/        ← FreeField app (port 3000, GPU)
├── tenmag-open-notebook/    ← Open Notebook app (port 8502, SurrealDB)
├── tenmag-blender-agent/    ← Blender Agent app (port 10102)
├── tenmag-trellis/          ← TRELLIS app (port 8000, GPU)
├── tenmag-yuvomi/           ← Yuvomi app (port 3000)
├── tenmag-jotty/            ← Jotty app (port 3000)
├── tenmag-notediscovery/    ← NoteDiscovery app (port 8000)
├── tenmag-tududi/           ← Tududi app (port 3002, PostgreSQL)
├── tenmag-synaptane/        ← Synaptane app (port 8000, PostgreSQL)
├── tenmag-docsgpt/          ← DocsGPT app (port 7091, Redis+PostgreSQL)
├── tenmag-searxng/          ← SearXNG app (port 8182)
├── tenmag-n8n/              ← n8n app (port 5678)
├── tenmag-vaultwarden/      ← Vaultwarden app (port 8089, requires HTTPS)
├── tenmag-anime-dub-manager/ ← Anime Dub Manager app (port 3000)
├── tenmag-arcreel/          ← ArcReel app (port 1241)
├── tenmag-synkinema/        ← Synkinema app (port 8080)
├── tenmag-ffmpeglab/        ← FFmpegLab app (port 8080)
├── tenmag-gamevault/        ← GameVault app (port 8080, PostgreSQL)
├── tenmag-questarr/         ← Questarr app (port 5000)
├── tenmag-romm/             ← RomM app (port 8080, MariaDB)
├── tenmag-retroassembly/    ← RetroAssembly app (port 8000)
├── tenmag-retroarch-web/    ← RetroArch Web app (port 8081)
├── tenmag-emulatorjs/       ← EmulatorJS app (port 8082)
├── tenmag-tesserae/         ← Tesserae app (port 8765, e-ink dashboard)
├── tenmag-navidrome/        ← Navidrome app (port 4533)
├── tenmag-actual/           ← Actual Budget app (port 5006)
├── tenmag-bookstack/        ← BookStack app (port 6875, MariaDB)
├── tenmag-yandex-disk/      ← Yandex.Disk Sync app (headless)
├── tenmag-openlist/         ← OpenList app (port 5244)
├── tenmag-selkies/          ← Selkies app (port 8083, GPU)
├── tenmag-godot/            ← Godot Web Editor app (port 8096)
├── tenmag-renplay/          ← RenPlay app (port 8097)
├── tenmag-flamenco/         ← Flamenco Render Farm app (port 8098)
├── tenmag-yue/              ← YuE music app (port 10600, GPU)
├── tenmag-uvr5/             ← UVR5 UI app (port 10086, GPU)
├── tenmag-whisper/          ← Faster-Whisper app (port 8600)
├── tenmag-kokoro/           ← Kokoro TTS app (port 8300)
├── tenmag-aifstudio/        ← AIFStudio app (port 9901)
├── tenmag-local-vtt/        ← Local-VTT app (port 8094)
├── tenmag-photoprism/       ← PhotoPrism app (port 2342)
├── tenmag-ollama/           ← Ollama app (port 11434, GPU)
├── tenmag-open-webui/       ← Open WebUI app (port 8095)
└── tenmag-llama-cpp/         ← llama.cpp app (port 8084, GPU, builds at install)
```

Each app folder contains `umbrel-app.yml` (the app card) and `docker-compose.yml`.

## Requirements

- UmbrelOS with **NVIDIA GPU drivers** (patched P104-100) installed for the AI apps
- External HDD mounted at `/mnt/data` for models, outputs and service data

### Create HDD folders before installing (must be owned by `umbrel`, UID 1000)

```bash
# AI models/output
sudo mkdir -p /mnt/data/ai-models/comfyui/{models,output,input}
sudo mkdir -p /mnt/data/ai-models/acestep/{outputs,models}
sudo mkdir -p /mnt/data/ai-models/voicebox/data
sudo mkdir -p /mnt/data/ai-models/mirli/data
sudo mkdir -p /mnt/data/ai-models/freefield/workspace
sudo mkdir -p /mnt/data/ai-models/trellis/outputs
sudo mkdir -p /mnt/data/services/blender-agent/data
# Productivity & knowledge
sudo mkdir -p /mnt/data/services/yuvomi/data
sudo mkdir -p /mnt/data/services/jotty/{data,config}
sudo mkdir -p /mnt/data/services/notediscovery/data
sudo mkdir -p /mnt/data/services/tududi/{pgdata,uploads,backups}
sudo mkdir -p /mnt/data/services/synaptane/{data,backups}
sudo mkdir -p /mnt/data/services/docsgpt/{indexes,inputs,vectors,postgres}
# Services
sudo mkdir -p /mnt/data/services/searxng/{config,cache}
sudo mkdir -p /mnt/data/services/n8n/data
sudo mkdir -p /mnt/data/services/vaultwarden/data
sudo mkdir -p /mnt/data/services/anime-dub-manager/data
# Photo & video
sudo mkdir -p /mnt/data/services/arcreel/{projects,claude}
sudo mkdir -p /mnt/data/services/synkinema/data
sudo mkdir -p /mnt/data/services/ffmpeglab/projects
# Productivity & knowledge (Open Notebook) and Gaming
sudo mkdir -p /mnt/data/services/open-notebook/{data,surreal}
sudo mkdir -p /mnt/data/services/tesserae/data
sudo mkdir -p /mnt/data/services/navidrome/{data,music}
sudo mkdir -p /mnt/data/services/actual/data
sudo mkdir -p /mnt/data/services/bookstack/{config,db}
sudo mkdir -p /mnt/data/services/yandex-disk/{config,sync}
sudo mkdir -p /mnt/data/services/openlist/data
sudo mkdir -p /mnt/data/services/gamevault/{files,media,savefiles,pgdata}
sudo mkdir -p /mnt/data/services/questarr/{data,downloads}
sudo mkdir -p /mnt/data/services/romm/{library,resources,assets,config,redis-data,mysql-data}
sudo mkdir -p /mnt/data/services/retroassembly/data
sudo mkdir -p /mnt/data/services/emulatorjs/{config,data}
sudo mkdir -p /mnt/data/services/renplay/{games,data}
sudo mkdir -p /mnt/data/services/flamenco/data
sudo mkdir -p /mnt/data/services/mvix/game
sudo mkdir -p /mnt/data/ai-models/yue/{models,outputs}
sudo mkdir -p /mnt/data/ai-models/uvr5/models
sudo mkdir -p /mnt/data/ai-models/uvr5/inputs
sudo mkdir -p /mnt/data/ai-models/uvr5/outputs
sudo mkdir -p /mnt/data/ai-models/whisper/cache
sudo mkdir -p /mnt/data/ai-models/kokoro/checkpoints
sudo mkdir -p /mnt/data/services/aifstudio/{db,storage}
sudo mkdir -p /mnt/data/services/dify/{storage,docker}
sudo mkdir -p /mnt/data/services/photoprism/{originals,import,storage}
sudo mkdir -p /mnt/data/services/ffmpeg-agent/data
sudo mkdir -p /mnt/data/ai-models/ollama/models
sudo mkdir -p /mnt/data/ai-models/llama-cpp/models
sudo mkdir -p /mnt/data/services/open-webui/data
sudo mkdir -p /mnt/data/services/local-vtt/data
sudo mkdir -p /mnt/data/media
sudo chown -R umbrel:umbrel /mnt/data
```

## How to add this store to Umbrel

1. Open **App Store** → ⋯ (three dots) → **Community App Stores**.
2. Paste this repository URL: `https://github.com/svatowl-tech/umbral-store`
3. Click **Add**. All apps appear with descriptions.

## Notes

- **Ports**: ComfyUI `8188`, ACE-Step `7860`, Voicebox `3900`, Mirli `17494`, FreeField `3000`(+`8000`), Blender Agent `10102`, TRELLIS `8000`(GPU),
  Open Notebook `8502`(+`5055`), Selkies `8083`, Godot Web Editor `8096`, Yuvomi `3000`,
  Jotty `3000`, NoteDiscovery `8000`, Tududi `3002`, Synaptane `8000`, DocsGPT `7091`,
  SearXNG `8182`, n8n `5678`, Vaultwarden `8089`, Anime Dub Manager `3000`,
  ArcReel `1241`, Synkinema `8080`, FFmpegLab `8080`, GameVault `8080`, Questarr `5000`,
  RomM `8080`, RetroAssembly `8000`, RetroArch Web `8081`, EmulatorJS `8082`,
  Tesserae `8765`(+`1883` MQTT), Navidrome `4533`, Actual `5006`, BookStack `6875`, OpenList `5244`,
  RenPlay `8097`, Flamenco Render Farm `8098`, mvix `8099`,
  YuE `10600`, Faster-Whisper `8600`, Kokoro `8300`, AIFStudio `9901`, Dify `8085`,
  PhotoPrism `2342`, FFmpeg Agent `8086`, Ollama `11434`, Open WebUI `8095`, UVR5 `10086`, llama.cpp `8084`,
  Local-VTT `8094`. Make sure they are free

- **UVR5 UI** builds from its upstream Dockerfile on first install (no prebuilt image), needs an
  NVIDIA RTX 2000+ GPU (CUDA 12.1), amd64 only, and downloads ~20 GB of models to `/mnt/data/ai-models/uvr5`.
- **Local-VTT** (AetherMap) runs two screens from one web app: the DM workspace at `/` and a clean
  player view at `/player`. Optional `GEMINI_API_KEY` / `POLZA_AI_API_KEY` enable AI helpers.
- **llama.cpp** builds its CUDA 12.6 / sm_61 (Pascal) image at first install. Put a GGUF model in
  `/mnt/data/ai-models/llama-cpp/models`, set `LLAMA_MODEL` to its filename, and it serves an OpenAI-compatible
  API at `http://<host>:8084/v1`. Point Open WebUI's OpenAI connection at that URL (any API key) instead of
  Ollama. After an umbrelOS update wipes Docker, the saved image + model survive on the data drive; re-run the
  container (`docker compose up` from this app's folder) or `docker load` a saved `llama-pascal.tar.gz`.
  (`sudo ss -tlnp` or Portainer).
- **Set secrets before first run**: DocsGPT (`INTERNAL_KEY` 16 hex, `ENCRYPTION_SECRET_KEY` 32 hex),
  Tududi (`TUDUDI_USER_EMAIL` / `TUDUDI_USER_PASSWORD` / `TUDUDI_SESSION_SECRET` / `TUDUDI_DB_PASSWORD`),
  Synaptane (`SYNAPTANE_DB_PASSWORD`), ArcReel (`AUTH_PASSWORD`), GameVault (`GAMEVAULT_DB_PASSWORD`),
  RomM (`ROMM_DB_PASSWD` / `ROMM_AUTH_SECRET_KEY`), Open Notebook (`OPEN_NOTEBOOK_ENCRYPTION_KEY`,
  optionally `OPEN_NOTEBOOK_PASSWORD`), Selkies (`SELKIES_PASSWD`, default login `ubuntu`),
  Tesserae (`TESSERAE_SECRET_KEY` via `openssl rand -hex 32`, pin before saving API keys; set `TESSERAE_HOST_IP` to your server LAN IP),
  BookStack (`APP_URL` full URL + `APP_KEY` via `docker run -it --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack:latest appkey`,
  plus `BOOKSTACK_DB_PASSWORD` / `BOOKSTACK_DB_ROOT_PASSWORD`),
  OpenList (`OPENLIST_ADMIN_PASSWORD`, printed in logs).
  Dify (`DIFY_SECRET_KEY` via `openssl rand -base64 42`, plus `DIFY_DB_PASSWORD`, `DIFY_REDIS_PASSWORD`,
  `DIFY_WEAVIATE_API_KEY`, `DIFY_SANDBOX_TOKEN` — set the same values across all containers).
- **RetroArch Web** bundles copyrighted ROMs and is large (~10 GB unpacked); its upstream repo is archived.
  **EmulatorJS** is deprecated/archived by LinuxServer.io (they recommend gaseous-server, RomM or WebRCade).
- **Blender Agent** needs no GPU — point `BLENDER_AGENT_ENDPOINT` / `BLENDER_AGENT_MODEL` at any OpenAI-compatible LLM (local Ollama or a cloud API).
- **TRELLIS** requires an NVIDIA GPU with >=16 GB VRAM; this image packages the original TRELLIS image-to-3D model (not TRELLIS.2).
- **amd64 only**: Mirli (Soundbox), FFmpegLab, FreeField and the Yandex.Disk Sync client have no arm64 image — they only run on x86_64.
- **Yandex.Disk Sync is headless** — it is a background CLI sync daemon with no web UI. Authorize once via
  `docker exec -it tenmag-yandex-disk yandex-disk setup`, then it syncs `/mnt/data/services/yandex-disk/sync` continuously.
- **Tesserae** uses the built-in MQTT broker on port `1883`; e-ink panels need to reach your server on the LAN.
  FreeField additionally needs an NVIDIA GPU (CUDA 13 / driver 580+, ~24 GB VRAM) and downloads ~23 GB of model weights on first start.
- **Flamenco** is the render-farm *manager*; each render worker is a separate container. Scale workers per the
  Flamenco docs. Rendering benefits from a GPU (enabled for NVIDIA).
- **Vaultwarden requires HTTPS** — set it up in Umbrel Settings before installing.
- AI containers request all GPUs via `count: all` in the compose files. If NVIDIA drivers
  break after an UmbrelOS update, the AI apps won't be able to use the GPU.
- **ArcReel** needs elevated container capabilities (`seccomp:unconfined`, `apparmor:unconfined`,
  `NET_ADMIN`) for its agent sandbox — it is included in the compose.
