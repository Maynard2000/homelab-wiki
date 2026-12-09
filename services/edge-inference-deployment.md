# Edge Inference Deployment Patterns

## Overview

The **agx-orin** node — an NVIDIA Jetson AGX Orin — serves as the edge AI worker in a tiered inference topology spanning three machines: `ai-master`, `z170n`, and `agx-orin`. This page documents what runs on the Orin, why each component exists, and how Ansible playbooks wire them together.

---

## 1. What Is Installed and Configured

| Component | Purpose | Port |
|---|---|---|
| **llama-server** (CUDA) | LLM inference — Qwen4-35B-A3B | `8080` |
| **STT Sidecar** (faster-whisper) | Speech-to-text via Whisper `small.en` | `8001` |
| **TTS Sidecar** (piper-tts) | Text-to-speech synthesis | `8880` |
| **Vision Model** (Qwen2.5-VL-7B) | On-demand image/multimodal inference | `8082` |

The node's roles are formally defined in `profile_infra.yaml` as **tier-2-deep-strategist** and **edge-ai-worker**, with **vision-inference** and **ml-offload** flagged as future capabilities. The node is part of active project **PRJ-001 (Homelab AI Cluster)**, owned by `maynard`, status `in_progress`.

---

## 2. What Each Service Does

### llama-server — Core LLM Inference

The primary service. A CUDA-accelerated `llama.cpp` server running the **Qwen4-35B-A3B** model (quantized to `UD-IQ4_XS`, split across two GGUF shards). It binds to `0.0.0.0:8080` with a 32,768-token context window, exposing an OpenAI-compatible API. This is the workhorse for text generation on the edge node.

**Deployed by:** `deploy-orin-llm.yml`

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** with the `small.en` model at `int8` precision. It exposes two endpoints:

- `GET /health` — liveness probe returning model name
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint accepting audio file uploads

The server runs inside an isolated Python venv at `/opt/raphael-multimodal/venv`, installed alongside `uvicorn`, `python-multipart`, `onnxruntime`, `soundfile`, and `numpy`.

**Deployed by:** `deploy-orin-multimodal.yml`

### TTS Sidecar — Text-to-Speech

A **piper-tts** service serving synthesized speech on port `8880`. Voice model files live under `/opt/raphael-multimodal/tts/voices/`. Shares the same Python venv as the STT sidecar.

**Deployed by:** `deploy-orin-multimodal.yml`

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B-Instruct** (quantized `Q4_K_M`) with its `mmproj-F16.gguf` projection file, served via `llama-server` on port `8082`. Models are downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`.

**Deployed by:** `deploy-orin-multimodal.yml`

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks target `agx-orin`:

| Playbook | Scope |
|---|---|
| `deploy-orin-llm.yml` | Builds CUDA `llama.cpp`, deploys core LLM server |
| `deploy-orin-multimodal.yml` | STT, TTS, and vision sidecars |

### Directory Layout on agx-orin

- `/opt/llama.cpp/build/bin/llama-server` — CUDA-compiled binary
- `/opt/raphael-multimodal/` — root for sidecar code
  - `stt/server.py` — STT FastAPI app
  - `tts/` — TTS scripts and voice models
  - `venv/` — isolated Python environment
- `/opt/models/` — GGUF model files
  - `qwen2.5-vl-7b/` — vision model + mmproj

### System Dependencies

The multimodal playbook installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl` via apt. The LLM playbook builds `llama.cpp` from source with CUDA support.

### Data Flow

1. **Text requests** → orchestrator routes to `agx-orin:8080` (llama-server) for deep reasoning tasks.
2. **Audio input** → STT sidecar (`:8001`) transcribes → text fed to LLM.
3. **LLM response** → TTS sidecar (`:8880`) synthesizes audio output.
4. **Image input** → Vision model (`:8082`) processes multimodal content on demand.

### Cluster Context

The `z170n` node (GTX 1080 Ti, CUDA arch 61) runs **Qwen2.5-Coder-14B-Instruct-Q4_K_M** on port `8080` with a 24,576-token context, deployed by `z170n.yml`. The orchestrator dispatches between `z170n` for code tasks and `agx-orin` for strategic/deep reasoning, forming a two-tier GPU inference mesh.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:40 AM EST.*
