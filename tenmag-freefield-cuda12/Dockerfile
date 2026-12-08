# FreeField CUDA 12.6 (Pascal-friendly) variant for the user's P104-100 rig.
#
# The official ghcr.io/neuregex/freefield:latest image hard-requires CUDA 13
# (PyTorch from PyPI) and refuses Pascal GPUs (compute capability < 7.5).
# That cannot run on a P104-100 (Pascal, sm_61).
#
# This image:
#   1. starts from the official freefield:latest (ComfyUI + custom nodes + studio),
#   2. reinstalls torch/torchvision/torchaudio from the CUDA 12.6 index
#      (cu126 — the last PyTorch line that ships sm_61/Pascal wheels),
#   3. patches infra/pod.py so the "GPU too old" banner does not fire on
#      Pascal (lower the compute-capability floor from (7,5) to (6,1)),
#      matching what the machine actually has.
#
# Build once on the Umbrel box (like tenmag-llama-cpp's llama-pascal:cu126):
#   docker build -t freefield-pascal:cu126 .
#   docker run --gpus all -p 3000:3000 -v freefield:/workspace freefield-pascal:cu126

FROM ghcr.io/neuregex/freefield:latest

# ---- 1. Swap torch to CUDA 12.6 (Pascal sm_61 wheels) ----
# cu126 is the last PyTorch line that ships Pascal kernels. torch 2.9.0+cu126
# is tested on GTX 1080 / P104 (Pascal). The base image's torch is CUDA 13.
RUN pip uninstall -y torch torchvision torchaudio && \
    pip install --no-cache-dir \
        torch==2.9.0+cu126 \
        torchvision==0.24.0+cu126 \
        torchaudio==2.9.0+cu126 \
        --index-url https://download.pytorch.org/whl/cu126

# ---- 2. Patch FreeField's GPU gate to allow Pascal (sm_61) ----
# infra/pod.py's gpu_problem() returns a "GPU too old" banner for compute
# capability < (7,5). A P104-100 is (6,1) — with torch cu126 it runs fine,
# so lower the floor so the banner does not fire. (It is only a warning
# shown in the studio, but removing it keeps the UI honest.)
RUN python - <<'PY'
from pathlib import Path
p = Path("/freefield/infra/pod.py")
src = p.read_text(encoding="utf-8")
old = 'tuple(info["cap"]) < (7, 5)'
new = 'tuple(info["cap"]) < (6, 1)'
assert old in src, "gpu_problem cap threshold not found — freefield pod.py layout changed?"
p.write_text(src.replace(old, new), encoding="utf-8")
print("patched gpu_problem cap floor: (7,5) -> (6,1)")
PY

# ---- 3. Sanity check ----
RUN python -c "import torch; print('torch', torch.__version__, 'cuda', torch.version.cuda, 'available', torch.cuda.is_available())"
RUN python -c "import ast; ast.parse(open('/freefield/infra/pod.py', encoding='utf-8').read()); print('pod.py syntax OK')"

EXPOSE 3000 8000
CMD ["python", "/freefield/infra/pod.py"]