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

The node's roles are formally defined in `profile_user.yaml` as **tier-2-deep-strategist** and **edge-ai-worker**, with **vision-inference** and **ml-offload** flagged as future capabilities. The node is part of active project **PRJ-001 (Homelab AI Cluster)**, owned by `maynard`, status `in_progress`.

---

## 2. What Each Service Does

### llama-server — Core LLM Inference

The primary service. A CUDA-accelerated `llama.cpp` server running the **Qwen4-35B-A3B** model (quantized to `UD-IQ4_XS`, split across two GGUF shards). It binds to `0.0.0.0:8080` with a 32,768-token context window, exposing an OpenAI-compatible API. This is the workhorse for text generation on the edge node.

**Deployed by:** `deploy-orin-llm.yml`

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** with the `small.en` model at `int8` precision. It exposes two endpoints:

- `GET /health` — liveness probe returning model name
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint accepting audio file uploads

The server runs inside an isolated Python venv at `/opt/raphael-multimodal/venv` and listens on port `8001`.

**Deployed by:** `deploy-orin-multimodal.yml`

### TTS Sidecar — Text-to-Speech

A **piper-tts** service serving voice synthesis on port `8880`. It shares the same Python venv and directory structure (`/opt/raphael-multimodal/tts/`) as the STT sidecar, with voice model files stored under `tts/voices/`.

**Deployed by:** `deploy-orin-multimodal.yml`

### Vision Model — On-Demand Multimodal Inference

**Qwen2.5-VL-7B-Instruct** (quantized to `Q4_K_M`) with its companion `mmproj-F16.gguf` projection file, downloaded from HuggingFace (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`). Stored at `/opt/models/qwen2.5-vl-7b/`. Served via `llama-server` on port `8082` for image and multimodal tasks.

**Deployed by:** `deploy-orin-multimodal.yml`

---

## 3. How It Is Deployed and Wired Together

### Directory Layout

All multimodal services live under a single root:

```
/opt/raphael-multimodal/
├── venv/          # Shared Python virtualenv
├── stt/           # STT server.py
├── tts/           # TTS server + voices/
/opt/models/
├── qwen2.5-vl-7b/ # GGUF + mmproj files
```

### Ansible Playbook Flow

Two playbooks target `agx-orin`:

1. **`deploy-orin-llm.yml`** — Installs `llama.cpp`, downloads the Qwen4-35B-A3B GGUF shards, and configures the core inference server on port `8080`.

2. **`deploy-orin-multimodal.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the venv, installs Python packages (`faster-whisper`, `piper-tts`, `fastapi`, `uvicorn`, `onnxruntime`), downloads the Qwen2.5-VL-7B GGUF and mmproj files, and writes the STT/TTS server scripts.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| llama-server (LLM) | `8080` | HTTP (OpenAI-compat) |
| STT Sidecar | `8001` | HTTP (FastAPI) |
| TTS Sidecar | `8880` | HTTP |
| Vision Model | `8082` | HTTP (OpenAI-compat) |

### Data Flow

- **Text requests** route to `llama-server:8080` for LLM generation.
- **Audio uploads** hit `STT:8001/v1/audio/transcriptions`, which transcribes via faster-whisper and returns text.
- **Text-to-speech** requests hit `TTS:8880`, which synthesizes audio via piper-tts.
- **Image/multimodal** requests route to `Vision:8082` using the Qwen2.5-VL-7B model with its mmproj projection layer.

All services are owned by user `maynard` and run under systemd supervision, ensuring automatic restart on failure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 03:27 PM EST.*
