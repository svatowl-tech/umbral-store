# llama.cpp (llama-server) built specifically for NVIDIA Pascal (sm_61 / GP104)
# CUDA 12.6 — matches the user's Pascal rig (P104), avoids CUDA 13 runner issues.
# -DCMAKE_CUDA_ARCHITECTURES=61: compile only for Pascal, no JIT timeouts.
# MMQ (dp4a) path is enabled at runtime via GGML_CUDA_FORCE_MMQ=1 — fast on Pascal.
# Based on the official llama.cpp .devops/cuda.Dockerfile "server" stage.

ARG LLAMA_VERSION=v1.1.1

# ---- Stage 1: build llama-server from source (CUDA 12.6 dev, sm_61) ----
FROM nvidia/cuda:12.6.0-devel-ubuntu22.04 AS build

ARG LLAMA_VERSION
ARG CUDA_DOCKER_ARCH=61

RUN apt-get update && \
    apt-get install -y gcc g++ build-essential cmake python3 python3-pip git libssl-dev libgomp1 \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone --depth 1 --branch ${LLAMA_VERSION} https://github.com/ggerganov/llama.cpp.git . && \
    cmake -B build \
      -DGGML_NATIVE=OFF \
      -DGGML_CUDA=ON \
      -DGGML_CUDA_FA_ALL_QUANTS=ON \
      -DGGML_BACKEND_DL=OFF \
      -DGGML_CPU_ALL_VARIANTS=OFF \
      -DLLAMA_BUILD_TESTS=OFF \
      -DLLAMA_BUILD_EXAMPLES=OFF \
      -DLLAMA_BUILD_SERVER=ON \
      -DCMAKE_CUDA_ARCHITECTURES=${CUDA_DOCKER_ARCH} \
      . && \
    cmake --build build --config Release -j$(nproc) --target llama-server && \
    mkdir -p /app/out && \
    cp build/bin/llama-server /app/out/llama-server

# ---- Stage 2: minimal runtime image (CUDA 12.6 runtime) ----
FROM nvidia/cuda:12.6.0-runtime-ubuntu22.04 AS runtime

RUN apt-get update && \
    apt-get install -y libgomp1 curl ca-certificates \
    && apt-get clean -y \
    && rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/*

# Some hosts mount the NVIDIA driver only here
ENV LD_LIBRARY_PATH=/usr/local/nvidia/lib64:/usr/local/nvidia/lib:${LD_LIBRARY_PATH}

COPY --from=build /app/out/llama-server /app/llama-server

# GGUF models are mounted here (from /mnt/data/ai-models/llama-cpp/models)
VOLUME /models
WORKDIR /app

HEALTHCHECK CMD [ "curl", "-f", "http://localhost:8080/health" ]

EXPOSE 8080
ENTRYPOINT [ "/app/llama-server" ]