# Tenmag Umbrel Store

A community app store for [UmbrelOS](https://umbrel.com/) with forty-two apps:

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
- **Dify** — visual LLM app platform to build AI workflows, agents & chatbots (`tenmag-dify`)
- **llama.cpp** — fast local LLM server built for NVIDIA Pascal (sm_61, CUDA 12.6), MMQ kernels & multi-GPU layer split (`tenmag-llama-cpp`)

**Productivity & knowledge**
- **Tududi** — task, project and notes manager with a calm interface (`tenmag-tududi`)
- **Synaptane** — team "second brain" stored in Git with semantic search and MCP (`tenmag-synaptane`)
- **DocsGPT** — AI chat with your documentation and knowledge base (`tenmag-docsgpt`)
- **Tesserae** — self-hosted e-ink dashboard server (weather, calendar, tasks) (`tenmag-tesserae`)

**Services & tools**
- **OpenList** — cloud storage hub, one web UI for all your clouds (`tenmag-openlist`)
- **Yandex.Disk Sync** — Dockerized Yandex.Disk CLI client for background sync (`tenmag-yandex-disk`)

**Media & dubbing**
- **Anime Dub Manager** — server-side dubbing/fandub studio with an AI agent and mobile control (`tenmag-anime-dub-manager`)
- **Faster-Whisper** — fast audio/video transcription with subtitle generation (`tenmag-whisper`)

**Photo & video**
- **ArcReel** — turn scripts and text into editable short videos (`tenmag-arcreel`)
- **Synkinema** — local-first multi-track video editor for people and AI agents (`tenmag-synkinema`)
- **FFmpegLab** — browser-based FFmpeg video editor with 30+ operations (`tenmag-ffmpeglab`)
- **FFmpeg Agent** — media processing (transcode/probe/extract) via MCP & REST for AI agents (`tenmag-ffmpeg-agent`)

**Gaming**
- **GameVault** — self-hosted "Steam" for DRM-free games (`tenmag-gamevault`)
- **Questarr** — automated game library & download manager for -arr users (`tenmag-questarr`)
- **RetroAssembly** — personal retro game "cabinet" in your browser (`tenmag-retroassembly`)
- **RetroArch Web** — RetroArch emulator in the browser with pre-loaded classic games (`tenmag-retroarch-web`)
- **EmulatorJS** — in-browser retro emulation frontend for many classic consoles (`tenmag-emulatorjs`)
- **Selkies** — low-latency accelerated web remote desktop streamed to a browser (`tenmag-selkies`)
- **Godot Web Editor** — official Godot 4 game engine editor, right in your browser (`tenmag-godot`)
- **RenPlay** — self-hosted Ren'Py visual-novel player with saves on your server (`tenmag-renplay`)
- **Flamenco Render Farm** — Blender render-farm manager with web dashboard, GPU rendering (`tenmag-flamenco`)
- **mvix** — play RPG Maker MV / MZ games in your browser (`tenmag-mvix`)
- **AIFStudio** — play & author interactive fiction (Z-machine/Glulx/TADS) with AI help (`tenmag-aifstudio`)
- **Mazat** — anime-style 3D character editor (VRM 1.0): rig chibi/anime/PS2 characters in the browser (`tenmag-mazat`)
- **Humanoit** — open-source 3D character editor: sculpt body & face, groom hair strands, design clothing and animate (`tenmag-humanoit`)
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
├── tenmag-dify/             ← Dify app (port 8130)
├── tenmag-tududi/           ← Tududi app (port 3002, PostgreSQL)
├── tenmag-synaptane/        ← Synaptane app (port 8000, PostgreSQL)
├── tenmag-docsgpt/          ← DocsGPT app (port 7091, Redis+PostgreSQL)
├── tenmag-anime-dub-manager/ ← Anime Dub Manager app (port 3000)
├── tenmag-arcreel/          ← ArcReel app (port 1241)
├── tenmag-synkinema/        ← Synkinema app (port 8080)
├── tenmag-ffmpeg-agent/     ← FFmpeg Agent app (port 8086)
├── tenmag-ffmpeglab/        ← FFmpegLab app (port 8080)
├── tenmag-gamevault/        ← GameVault app (port 8080, PostgreSQL)
├── tenmag-questarr/         ← Questarr app (port 5000)
├── tenmag-retroassembly/    ← RetroAssembly app (port 8000)
├── tenmag-retroarch-web/    ← RetroArch Web app (port 8081)
├── tenmag-emulatorjs/       ← EmulatorJS app (port 8082)
├── tenmag-tesserae/         ← Tesserae app (port 8765, e-ink dashboard)
├── tenmag-yandex-disk/      ← Yandex.Disk Sync app (headless)
├── tenmag-openlist/         ← OpenList app (port 5244)
├── tenmag-mvix/             ← mvix app (port 8099)
├── tenmag-selkies/          ← Selkies app (port 8083, GPU)
├── tenmag-godot/            ← Godot Web Editor app (port 8096)
├── tenmag-renplay/          ← RenPlay app (port 8097)
├── tenmag-flamenco/         ← Flamenco Render Farm app (port 8098)
├── tenmag-yue/              ← YuE music app (port 10600, GPU)
├── tenmag-uvr5/             ← UVR5 UI app (port 10086, GPU)
├── tenmag-whisper/          ← Faster-Whisper app (port 8600)
├── tenmag-aifstudio/        ← AIFStudio app (port 9901)
├── tenmag-local-vtt/        ← Local-VTT app (port 8094)
├── tenmag-mazat/           ← Mazat character editor app (port 8141)
├── tenmag-humanoit/        ← Humanoit character editor app (port 8142)
└── tenmag-llama-cpp/         ← llama.cpp app (port 8084, GPU, local image)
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
sudo mkdir -p /mnt/data/services/tududi/{pgdata,uploads,backups}
sudo mkdir -p /mnt/data/services/synaptane/{data,backups}
sudo mkdir -p /mnt/data/services/docsgpt/{indexes,inputs,vectors,postgres}
# Services
sudo mkdir -p /mnt/data/services/anime-dub-manager/data
# Photo & video
sudo mkdir -p /mnt/data/services/arcreel/{projects,claude}
sudo mkdir -p /mnt/data/services/synkinema/data
sudo mkdir -p /mnt/data/services/ffmpeglab/projects
# Productivity & knowledge (Open Notebook) and Gaming
sudo mkdir -p /mnt/data/services/open-notebook/{data,surreal}
sudo mkdir -p /mnt/data/services/tesserae/data
sudo mkdir -p /mnt/data/services/yandex-disk/{config,sync}
sudo mkdir -p /mnt/data/services/openlist/data
sudo mkdir -p /mnt/data/services/gamevault/{files,media,savefiles,pgdata}
sudo mkdir -p /mnt/data/services/questarr/{data,downloads}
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
sudo mkdir -p /mnt/data/services/aifstudio/{db,storage}
sudo mkdir -p /mnt/data/services/dify/{storage,docker}
sudo mkdir -p /mnt/data/services/ffmpeg-agent/data
sudo mkdir -p /mnt/data/ai-models/llama-cpp/models
sudo mkdir -p /mnt/data/services/local-vtt/data
sudo mkdir -p /mnt/data/services/mazat/data
sudo mkdir -p /mnt/data/media
sudo chown -R umbrel:umbrel /mnt/data
```

## How to add this store to Umbrel

1. Open **App Store** → ⋯ (three dots) → **Community App Stores**.
2. Paste this repository URL: `https://github.com/svatowl-tech/umbral-store`
3. Click **Add**. All apps appear with descriptions.

## Notes

- **Ports**: Acestep `7860`, Aifstudio `9901`, Anime Dub Manager `8102`, Arcreel `1241`,
  Blender Agent `8138`, Comfyui `8188`, Comfyui Cuda12 `8189`, Dify `8130`, Docsgpt `7091`,
  Emulatorjs `8127`, Ffmpeg Agent `8131`, Ffmpeglab `8114`, Flamenco `8136`, Freefield `8107`,
  Freefield Cuda12 `8108`, Freellmapi `8104`, Game Asset Studio `8140`, Gamevault `8115`,
  Godot `8134`, Humanoit `8142`, Llama Cpp `8129`, Local Vtt `8132`, Mirli `17494`, Mvix `8137`, Mazat `8141`,
  Open Notebook `8502`, Openlist `5244`, Questarr `8120`, Renplay `8097`, Retroarch Web `8126`,
  Retroassembly `8109`, Selkies `8128`, Synaptane `8110`, Synkinema `8117`, Tesserae `8139`,
  Trellis `8113`, Tududi `8118`, Uvr5 `10086`, Voicebox `3900`, Whisper `8600`, Yue `10600`.
  (Yandex.Disk Sync is headless — no port.) Make sure they are free

- **UVR5 UI** runs a pre-built Pascal image `ghcr.io/svatowl-tech/uvr5-pascal:latest` (CUDA 12.1,
  torch 2.4.0+cu121 — sm_61/Pascal compatible), amd64 only, and downloads ~20 GB of models to
  `/mnt/data/ai-models/uvr5`.
- **Local-VTT** (AetherMap) runs two screens from one web app: the DM workspace at `/` and a clean
  player view at `/player`. Optional `GEMINI_API_KEY` / `POLZA_AI_API_KEY` enable AI helpers.
- **llama.cpp** runs a pre-built local image `llama-pascal:cu126`. Build it once via
  `sudo docker build -t llama-pascal:cu126 tenmag-llama-cpp/` (CUDA 12.6, sm_61 / Pascal, MMQ kernels).
  Put a GGUF in `/mnt/data/ai-models/llama-cpp/models`, set `LLAMA_MODEL` to its filename, and it serves
  an OpenAI-compatible API at `http://<host>:8084/v1` for Open WebUI.
  container (`docker compose up` from this app's folder) or `docker load` a saved `llama-pascal.tar.gz`.
  (`sudo ss -tlnp` or Portainer).
- **Set secrets before first run**: DocsGPT (`INTERNAL_KEY` 16 hex, `ENCRYPTION_SECRET_KEY` 32 hex),
  Tududi (`TUDUDI_USER_EMAIL` / `TUDUDI_USER_PASSWORD` / `TUDUDI_SESSION_SECRET` / `TUDUDI_DB_PASSWORD`),
  Synaptane (`SYNAPTANE_DB_PASSWORD`), ArcReel (`AUTH_PASSWORD`), GameVault (`GAMEVAULT_DB_PASSWORD`),
  Open Notebook (`OPEN_NOTEBOOK_ENCRYPTION_KEY`,
  optionally `OPEN_NOTEBOOK_PASSWORD`), Selkies (`SELKIES_PASSWD`, default login `ubuntu`),
  Tesserae (`TESSERAE_SECRET_KEY` via `openssl rand -hex 32`, pin before saving API keys; set `TESSERAE_HOST_IP` to your server LAN IP),
  OpenList (`OPENLIST_ADMIN_PASSWORD`, printed in logs).
  Dify (`DIFY_SECRET_KEY` via `openssl rand -base64 42`, plus `DIFY_DB_PASSWORD`, `DIFY_REDIS_PASSWORD`,
  `DIFY_WEAVIATE_API_KEY`, `DIFY_SANDBOX_TOKEN` — set the same values across all containers).
- **RetroArch Web** bundles copyrighted ROMs and is large (~10 GB unpacked); its upstream repo is archived.
  **EmulatorJS** is deprecated/archived by LinuxServer.io (they recommend gaseous-server or WebRCade).
- **Blender Agent** needs no GPU — point `BLENDER_AGENT_ENDPOINT` / `BLENDER_AGENT_MODEL` at any OpenAI-compatible LLM (local or cloud API).
- **TRELLIS** uses `ghcr.io/svatowl-tech/trellis-pascal:latest` (CUDA extensions recompiled for
  sm_61/Pascal). Still requires >=16 GB VRAM, so on 4x P104-100 (8 GB each) expect it to run only small meshes.
- **amd64 only**: FFmpegLab, FreeField, UVR5 and the Yandex.Disk Sync client have no arm64 image — they only run on x86_64.
- **Yandex.Disk Sync is headless** — it is a background CLI sync daemon with no web UI. Authorize once via
  `docker exec -it tenmag-yandex-disk yandex-disk setup`, then it syncs `/mnt/data/services/yandex-disk/sync` continuously.
- **Tesserae** uses the built-in MQTT broker on port `1883`; e-ink panels need to reach your server on the LAN.
- **Flamenco** is the render-farm *manager*; each render worker is a separate container. Scale workers per the
  Flamenco docs. Rendering benefits from a GPU (enabled for NVIDIA).
- AI containers request all GPUs via `count: all` in the compose files. If NVIDIA drivers
  break after an UmbrelOS update, the AI apps won't be able to use the GPU.
- **ArcReel** needs elevated container capabilities (`seccomp:unconfined`, `apparmor:unconfined`,
  `NET_ADMIN`) for its agent sandbox — it is included in the compose.


## Pascal (NVIDIA P104-100) compatibility

This store targets a Pascal rig (4x NVIDIA P104-100, compute capability 6.1 / sm_61).
CUDA 13 dropped Pascal and PyTorch dropped it from 2.10.0 (cu128) onwards, so any AI image
built for those is rebuilt here to run on Pascal.

GPU apps that use a **Pascal-compatible rebuild** (`ghcr.io/svatowl-tech/<app>-pascal`):

| App | Base | Why it needed a rebuild |
|-----|------|-------------------------|
| **FreeField** | `ghcr.io/neuregex/freefield` | upstream torch cu130 (CUDA 13) |
| **ComfyUI** | `ghcr.io/pixeloven/comfyui/core:cuda-latest` | CUDA 13.0 torch cu130 |
| **Game Asset Studio** | ComfyUI + Studio Audio (source) | upstream torch cu130 / sm_120 SageAttention |
| **TRELLIS** | `kolonex/trellis-api` | CUDA exts compiled Ampere-only (sm_86) |
| **Voicebox** (VoiceStudio) | `palashdeb/omnivoice-studio` | upstream torch 2.10.0+cu128 (no Pascal) |
| **UVR5** | AdamRopelewski/UVR5-UI-Docker (source) | no published image; torch 2.4.0+cu121 |
| **Mirli** (Soundbox) | `ghcr.io/hamsanders/soundbox` | CPU backend pinned (runs anywhere) |
| **ACE-Step** | `nvidia/cuda:12.6.0` + ACE-Step source | upstream CMD runs `--bf16 true` (Pascal has no bf16) |
| **Mazat** | static Vite site (source) | no GPU — nginx image baked from maravillalabs/mazat source |
| **Humanoit** | static Vite SPA + Node server (source) | no GPU — image baked from azakhary/humanoit source |

Mazat and Humanoit need no GPU at all (browser 3D editors; Humanoit is a static Vite SPA served by a small Node.js server).

Apps that already run on Pascal without a rebuild: Anime Dub Manager (torch 2.2.2+cu121),
Blender Agent, Dify, Flamenco, Selkies (GPU passthrough), Faster-Whisper (CTranslate2),
YuE (torch 2.5.1+cu124, VRAM permitting), and all CPU-only apps.

All Pascal images are published to **GHCR** under the `svatowl-tech` user namespace and rebuilt
automatically by the `PascalCudaAI` GitHub Actions workflow.

