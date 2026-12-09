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

A **piper-tts** service serving synthesized speech on port `8880`. Voice model files are stored under `/opt/raphael-multimodal/tts/voices/`. Like the STT sidecar, it runs in the shared venv with `onnxruntime` for inference.

### Vision Model — Multimodal Inference

**Qwen2.5-VL-7B-Instruct** (quantized `Q4_K_M`) with its `mmproj-F16` multimodal projector. Models are stored at `/opt/models/qwen2.5-vl-7b/`. Served on-demand via `llama-server` on port `8082` for image and multimodal tasks.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks target `agx-orin`:

| Playbook | Scope |
|---|---|
| `deploy-orin-llm.yml` | Core llama-server + Qwen4-35B-A3B |
| `deploy-orin-multimodal.yml` | STT, TTS, Vision sidecars |

### Directory Layout

- `/opt/raphael-multimodal/` — root for sidecar code, venv, voices
- `/opt/models/` — GGUF model files (vision, etc.)
- `/opt/llama.cpp/build/bin/llama-server` — shared llama.cpp binary

### Key Deployment Steps (from `deploy-orin-multimodal.yml`)

1. **System deps** — installs `python3-venv`, `ffmpeg`, `libsndfile1`, `curl`
2. **Directory structure** — creates `/opt/raphael-multimodal/{stt,tts,tts/voices}` and `/opt/models/qwen2.5-vl-7b/`
3. **Python venv** — isolated venv at `/opt/raphael-multimodal/venv`
4. **Pip packages** — `fastapi`, `uvicorn`, `faster-whisper`, `piper-tts`, `onnxruntime`, `soundfile`, `numpy`
5. **Model download** — fetches `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf` and `mmproj-F16.gguf` from HuggingFace (unsloth repo)
6. **Service scripts** — writes `server.py` for STT (and analogous TTS server)

### Port Map

- **8080** — primary LLM inference (llama-server, Qwen4-35B-A3B)
- **8082** — vision/multimodal inference (llama-server, Qwen2.5-VL-7B)
- **8001** — STT sidecar (faster-whisper)
- **8880** — TTS sidecar (piper-tts)

### Relationship to z170n

The `z170n` node runs a separate `llama.cpp` instance with **Qwen2.5-Coder-14B-Instruct** (`Q4_K_M`) on a GTX 1080 Ti (CUDA arch `61`), also on port `8080` with a 24,576-token context. The orchestrator routes coding tasks to `z170n` and general/strategic tasks to `agx-orin`, forming a complementary inference pair.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:59 PM EST.*
