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

The server runs inside an isolated Python venv at `/opt/raphael-multimodal/venv`, launched via `uvicorn`.

### TTS Sidecar — Text-to-Speech

A **piper-tts** service serving synthesized speech on port `8880`. Voice model files are stored under `/opt/raphael-multimodal/tts/voices/`. Like the STT sidecar, it shares the same Python venv and is deployed by the same playbook.

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B-Instruct** (quantized to `Q4_K_M`) with its `mmproj-F16` multimodal projection file, served via `llama-server` on port `8082`. Models are downloaded from HuggingFace (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`. This enables image understanding and visual Q&A at the edge.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks target `agx-orin`:

- **`deploy-orin-llm.yml`** — installs `llama.cpp`, downloads the Qwen4-35B-A3B GGUF shards, and configures the core inference server on port `8080`.
- **`deploy-orin-multimodal.yml`** — installs system audio dependencies (`ffmpeg`, `libsndfile1`), creates the `/opt/raphael-multimodal/` directory tree, provisions a Python venv, installs `faster-whisper`, `piper-tts`, `FastAPI`, `uvicorn`, and `onnxruntime`, downloads the Qwen2.5-VL-7B GGUF + mmproj files, and writes the STT/TTS server scripts.

### Directory Layout

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | STT, TTS, and venv root |
| `/opt/raphael-multimodal/stt/` | STT `server.py` |
| `/opt/raphael-multimodal/tts/voices/` | Piper voice models |
| `/opt/models/qwen2.5-vl-7b/` | Vision GGUF + mmproj |
| `/opt/llama.cpp/build/bin/` | `llama-server` binary |

### Data Flow

1. **Text requests** hit `llama-server` on `:8080` → OpenAI-compatible `/v1/chat/completions`.
2. **Audio uploads** hit the STT sidecar on `:8001` → transcribed text returned.
3. **Text-to-speech requests** hit the TTS sidecar on `:8880` → audio stream returned.
4. **Image/multimodal requests** hit the vision `llama-server` on `:8082` → visual analysis returned.

All services bind to `0.0.0.0`, making them reachable from `ai-master` and `z170n` on the local network. The orchestrator on `ai-master` routes requests to the appropriate node based on task type — text generation may go to `z170n` (GTX 1080 Ti, `Qwen2.5-Coder-14B` on port `8080`) or `agx-orin` depending on model size and capability requirements.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:47 AM EST.*
