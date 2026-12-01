# Tenmag Umbral Store

A community app store for [UmbrelOS](https://umbrel.com/) with eight apps:

**AI generation**
- **ComfyUI** — node-based interface for Stable Diffusion, image and video generation (`myai-comfyui`)
- **ACE-Step** — music generation from text prompts (`myai-acestep`)
- **Voicebox** — local voice cloning, voice design and video dubbing (VoiceStudio, `myai-voicebox`)

**Services & tools**
- **SearXNG** — private metasearch engine (`myai-searxng`)
- **n8n** — workflow automation (`myai-n8n`)
- **Vaultwarden** — Bitwarden-compatible password server (`myai-vaultwarden`)

**Media & dubbing**
- **NOCTURNE** — cinematic media center with a Jellyfin-compatible gateway (`myai-nocturne`)
- **Anime Dub Manager** — server-side dubbing/fandub studio with an AI agent and mobile control (`myai-anime-dub-manager`)

## Structure

```
umbral-store/
├── umbrel-app-store.yml   ← store manifest (id: myai, name: Tenmag Umbral Store)
├── myai-comfyui/          ← ComfyUI app (port 8188)
├── myai-acestep/          ← ACE-Step app (port 7860)
├── myai-voicebox/         ← Voicebox app (port 3900)
├── myai-searxng/          ← SearXNG app (port 8182)
├── myai-n8n/              ← n8n app (port 5678)
├── myai-vaultwarden/      ← Vaultwarden app (port 8089, requires HTTPS)
├── myai-nocturne/         ← NOCTURNE app (port 8100)
└── myai-anime-dub-manager/ ← Anime Dub Manager app (port 3000)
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
# Services
sudo mkdir -p /mnt/data/services/searxng/{config,cache}
sudo mkdir -p /mnt/data/services/n8n/data
sudo mkdir -p /mnt/data/services/vaultwarden/data
sudo mkdir -p /mnt/data/services/nocturne/config
sudo mkdir -p /mnt/data/services/anime-dub-manager/data
sudo mkdir -p /mnt/data/media
sudo chown -R umbrel:umbrel /mnt/data
```

## How to add this store to Umbrel

1. Open **App Store** → ⋯ (three dots) → **Community App Stores**.
2. Paste this repository URL: `https://github.com/svatowl-tech/umbral-store`
3. Click **Add**. All apps appear with descriptions.

## Notes

- **Ports**: ComfyUI `8188`, ACE-Step `7860`, Voicebox `3900`, SearXNG `8182`, n8n `5678`,
  Vaultwarden `8089`, NOCTURNE `8100`, Anime Dub Manager `3000`. Make sure they are free
  (`sudo ss -tlnp` or Portainer).
- **Placeholder images**: NOCTURNE has no ready-made server image yet — set the
  correct Docker tag in their `docker-compose.yml` before installing.
- **Vaultwarden requires HTTPS** — set it up in Umbrel Settings before installing.
- AI containers request all GPUs via `count: all` in the compose files. If NVIDIA drivers
  break after an UmbrelOS update, the AI apps won't be able to use the GPU.