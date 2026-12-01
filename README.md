# Tenmag Umbral Store

A community app store for [UmbrelOS](https://umbrel.com/) with thirty-three apps:

**AI generation**
- **ComfyUI** — node-based interface for Stable Diffusion, image and video generation (`myai-comfyui`)
- **ACE-Step** — music generation from text prompts (`myai-acestep`)
- **Voicebox** — local voice cloning, voice design and video dubbing (VoiceStudio, `myai-voicebox`)
- **Mirli (Soundbox)** — local AI audio studio: SFX, music, TTS and voice cloning (`myai-mirli`)
- **FreeField** — open-source "Higgsfield" on ComfyUI: 120 image/video AI apps, all open weights (`myai-freefield`)
- **Open Notebook** — privacy-first alternative to Google NotebookLM (`myai-open-notebook`)

**Productivity & knowledge**
- **Yuvomi** — self-hosted family planner: tasks, calendar, budget, meals (`myai-yuvomi`)
- **Jotty** — lightweight notes and checklists with server-side encryption (`myai-jotty`)
- **NoteDiscovery** — privacy-focused technical notes with LaTeX, Mermaid and code highlighting (`myai-notediscovery`)
- **Tududi** — task, project and notes manager with a calm interface (`myai-tududi`)
- **Synaptane** — team "second brain" stored in Git with semantic search and MCP (`myai-synaptane`)
- **DocsGPT** — AI chat with your documentation and knowledge base (`myai-docsgpt`)
- **Actual Budget** — private envelope budgeting and finance tracking (`myai-actual`)
- **BookStack** — self-hosted wiki and documentation platform for home (`myai-bookstack`)
- **Tesserae** — self-hosted e-ink dashboard server (weather, calendar, tasks) (`myai-tesserae`)

**Services & tools**
- **SearXNG** — private metasearch engine (`myai-searxng`)
- **n8n** — workflow automation (`myai-n8n`)
- **Vaultwarden** — Bitwarden-compatible password server (`myai-vaultwarden`)
- **OpenList** — cloud storage hub, one web UI for all your clouds (`myai-openlist`)
- **Yandex.Disk Sync** — Dockerized Yandex.Disk CLI client for background sync (`myai-yandex-disk`)

**Media & dubbing**
- **NOCTURNE** — cinematic media center with a Jellyfin-compatible gateway (`myai-nocturne`)
- **Anime Dub Manager** — server-side dubbing/fandub studio with an AI agent and mobile control (`myai-anime-dub-manager`)
- **Navidrome** — your personal Spotify, open-source Subsonic-compatible music server (`myai-navidrome`)

**Photo & video**
- **ArcReel** — turn scripts and text into editable short videos (`myai-arcreel`)
- **Synkinema** — local-first multi-track video editor for people and AI agents (`myai-synkinema`)
- **FFmpegLab** — browser-based FFmpeg video editor with 30+ operations (`myai-ffmpeglab`)

**Gaming**
- **GameVault** — self-hosted "Steam" for DRM-free games (`myai-gamevault`)
- **Questarr** — automated game library & download manager for -arr users (`myai-questarr`)
- **RomM** — self-hosted ROM manager and in-browser retro game player (`myai-romm`)
- **RetroAssembly** — personal retro game "cabinet" in your browser (`myai-retroassembly`)
- **RetroArch Web** — RetroArch emulator in the browser with pre-loaded classic games (`myai-retroarch-web`)
- **EmulatorJS** — in-browser retro emulation frontend for many classic consoles (`myai-emulatorjs`)
- **Selkies** — low-latency accelerated web remote desktop streamed to a browser (`myai-selkies`)

## Structure

```
umbral-store/
├── umbrel-app-store.yml   ← store manifest (id: myai, name: Tenmag Umbral Store)
├── myai-comfyui/          ← ComfyUI app (port 8188, GPU)
├── myai-acestep/          ← ACE-Step app (port 7860, GPU)
├── myai-voicebox/         ← Voicebox app (port 3900, GPU)
├── myai-mirli/            ← Mirli (Soundbox) app (port 17494, GPU)
├── myai-freefield/        ← FreeField app (port 3000, GPU)
├── myai-open-notebook/    ← Open Notebook app (port 8502, SurrealDB)
├── myai-yuvomi/           ← Yuvomi app (port 3000)
├── myai-jotty/            ← Jotty app (port 3000)
├── myai-notediscovery/    ← NoteDiscovery app (port 8000)
├── myai-tududi/           ← Tududi app (port 3002, PostgreSQL)
├── myai-synaptane/        ← Synaptane app (port 8000, PostgreSQL)
├── myai-docsgpt/          ← DocsGPT app (port 7091, Redis+PostgreSQL)
├── myai-searxng/          ← SearXNG app (port 8182)
├── myai-n8n/              ← n8n app (port 5678)
├── myai-vaultwarden/      ← Vaultwarden app (port 8089, requires HTTPS)
├── myai-nocturne/         ← NOCTURNE app (port 8100)
├── myai-anime-dub-manager/ ← Anime Dub Manager app (port 3000)
├── myai-arcreel/          ← ArcReel app (port 1241)
├── myai-synkinema/        ← Synkinema app (port 8080)
├── myai-ffmpeglab/        ← FFmpegLab app (port 8080)
├── myai-gamevault/        ← GameVault app (port 8080, PostgreSQL)
├── myai-questarr/         ← Questarr app (port 5000)
├── myai-romm/             ← RomM app (port 8080, MariaDB)
├── myai-retroassembly/    ← RetroAssembly app (port 8000)
├── myai-retroarch-web/    ← RetroArch Web app (port 8081)
├── myai-emulatorjs/       ← EmulatorJS app (port 8082)
├── myai-tesserae/         ← Tesserae app (port 8765, e-ink dashboard)
├── myai-navidrome/        ← Navidrome app (port 4533)
├── myai-actual/           ← Actual Budget app (port 5006)
├── myai-bookstack/        ← BookStack app (port 6875, MariaDB)
├── myai-yandex-disk/      ← Yandex.Disk Sync app (headless)
├── myai-openlist/         ← OpenList app (port 5244)
└── myai-selkies/          ← Selkies app (port 8083, GPU)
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
sudo mkdir -p /mnt/data/services/nocturne/config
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
sudo mkdir -p /mnt/data/media
sudo chown -R umbrel:umbrel /mnt/data
```

## How to add this store to Umbrel

1. Open **App Store** → ⋯ (three dots) → **Community App Stores**.
2. Paste this repository URL: `https://github.com/svatowl-tech/umbral-store`
3. Click **Add**. All apps appear with descriptions.

## Notes

- **Ports**: ComfyUI `8188`, ACE-Step `7860`, Voicebox `3900`, Mirli `17494`, FreeField `3000`(+`8000`),
  Open Notebook `8502`(+`5055`), Selkies `8083`, Yuvomi `3000`,
  Jotty `3000`, NoteDiscovery `8000`, Tududi `3002`, Synaptane `8000`, DocsGPT `7091`,
  SearXNG `8182`, n8n `5678`, Vaultwarden `8089`, NOCTURNE `8100`, Anime Dub Manager `3000`,
  ArcReel `1241`, Synkinema `8080`, FFmpegLab `8080`, GameVault `8080`, Questarr `5000`,
  RomM `8080`, RetroAssembly `8000`, RetroArch Web `8081`, EmulatorJS `8082`,
  Tesserae `8765`(+`1883` MQTT), Navidrome `4533`, Actual `5006`, BookStack `6875`, OpenList `5244`. Make sure they are free
  (`sudo ss -tlnp` or Portainer).
- **Placeholder images**: NOCTURNE has no ready-made server image yet — set the
  correct Docker tag in its `docker-compose.yml` before installing.
- **Set secrets before first run**: DocsGPT (`INTERNAL_KEY` 16 hex, `ENCRYPTION_SECRET_KEY` 32 hex),
  Tududi (`TUDUDI_USER_EMAIL` / `TUDUDI_USER_PASSWORD` / `TUDUDI_SESSION_SECRET` / `TUDUDI_DB_PASSWORD`),
  Synaptane (`SYNAPTANE_DB_PASSWORD`), ArcReel (`AUTH_PASSWORD`), GameVault (`GAMEVAULT_DB_PASSWORD`),
  RomM (`ROMM_DB_PASSWD` / `ROMM_AUTH_SECRET_KEY`), Open Notebook (`OPEN_NOTEBOOK_ENCRYPTION_KEY`,
  optionally `OPEN_NOTEBOOK_PASSWORD`), Selkies (`SELKIES_PASSWD`, default login `ubuntu`),
  Tesserae (`TESSERAE_SECRET_KEY` via `openssl rand -hex 32`, pin before saving API keys; set `TESSERAE_HOST_IP` to your server LAN IP),
  BookStack (`APP_URL` full URL + `APP_KEY` via `docker run -it --rm --entrypoint /bin/bash lscr.io/linuxserver/bookstack:latest appkey`,
  plus `BOOKSTACK_DB_PASSWORD` / `BOOKSTACK_DB_ROOT_PASSWORD`),
  OpenList (`OPENLIST_ADMIN_PASSWORD`, printed in logs).
- **RetroArch Web** bundles copyrighted ROMs and is large (~10 GB unpacked); its upstream repo is archived.
  **EmulatorJS** is deprecated/archived by LinuxServer.io (they recommend gaseous-server, RomM or WebRCade).
- **amd64 only**: Mirli (Soundbox), FFmpegLab, FreeField and the Yandex.Disk Sync client have no arm64 image — they only run on x86_64.
- **Yandex.Disk Sync is headless** — it is a background CLI sync daemon with no web UI. Authorize once via
  `docker exec -it myai-yandex-disk yandex-disk setup`, then it syncs `/mnt/data/services/yandex-disk/sync` continuously.
- **Tesserae** uses the built-in MQTT broker on port `1883`; e-ink panels need to reach your server on the LAN.
  FreeField additionally needs an NVIDIA GPU (CUDA 13 / driver 580+, ~24 GB VRAM) and downloads ~23 GB of model weights on first start.
- **Vaultwarden requires HTTPS** — set it up in Umbrel Settings before installing.
- AI containers request all GPUs via `count: all` in the compose files. If NVIDIA drivers
  break after an UmbrelOS update, the AI apps won't be able to use the GPU.
- **ArcReel** needs elevated container capabilities (`seccomp:unconfined`, `apparmor:unconfined`,
  `NET_ADMIN`) for its agent sandbox — it is included in the compose.