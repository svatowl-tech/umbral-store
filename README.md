# Tenmag Umbral Store

A community app store for [UmbrelOS](https://umbrel.com/) with two AI apps:

- **ComfyUI** — node-based interface for Stable Diffusion, image and video generation (`myai-comfyui`)
- **ACE-Step** — music generation from text prompts (`myai-acestep`)

## Structure

```
umbral-store/
├── umbrel-app-store.yml   ← store manifest (id: myai, name: Tenmag Umbral Store)
├── myai-comfyui/          ← ComfyUI app
│   ├── umbrel-app.yml
│   └── docker-compose.yml
└── myai-acestep/          ← ACE-Step app
    ├── umbrel-app.yml
    └── docker-compose.yml
```

## Requirements

- UmbrelOS with **NVIDIA GPU drivers** (patched P104-100) installed
- External HDD mounted at `/mnt/data` for models and outputs

### Create HDD folders before installing (must be owned by `umbrel`, UID 1000)

```bash
sudo mkdir -p /mnt/data/ai-models/comfyui/{models,output,input}
sudo mkdir -p /mnt/data/ai-models/acestep/{outputs,models}
sudo chown -R umbrel:umbrel /mnt/data/ai-models
```

## How to add this store to Umbrel

1. Open **App Store** → ⋯ (three dots) → **Community App Stores**.
2. Paste this repository URL: `https://github.com/svatowl-tech/umbral-store`
3. Click **Add**. ComfyUI and ACE-Step appear with descriptions.

## Notes

- **Ports**: ComfyUI uses `8188`, ACE-Step uses `7860`. Make sure they are free
  (`sudo ss -tlnp` or check Portainer).
- Both containers request all GPUs via `count: all` in the compose files.
- If NVIDIA drivers break after an UmbrelOS update, the apps won't be able to use the GPU.