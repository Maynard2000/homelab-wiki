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

The server writes uploaded audio to a temp file, runs Whisper inference, and returns the transcript as JSON.

**Deployed by:** `deploy-orin-multimodal.yml`

### TTS Sidecar — Text-to-Speech

A FastAPI server using **piper-tts** for low-latency speech synthesis. Runs on port `8880` and accepts text input, returning synthesized audio.

**Deployed by:** `deploy-orin-multimodal.yml`

### Vision Model — On-Demand Multimodal Inference

**Qwen2.5-VL-7B-Instruct** (quantized to `Q4_K_M`) with its `mmproj-F16.gguf` projection file. Deployed to `/opt/models/qwen2.5-vl-7b/` and served on-demand via llama-server on port `8082`. Handles image understanding and multimodal prompts.

**Deployed by:** `deploy-orin-multimodal.yml`

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Scope |
|---|---|---|
| `deploy-orin-llm.yml` | `agx-orin` | Core llama-server + Qwen4 model |
| `deploy-orin-multimodal.yml` | `agx-orin` | STT, TTS, Vision sidecars |

### Directory Layout

All multimodal services live under `/opt/raphael-multimodal/`:

- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/` — TTS app + voices directory
- `/opt/raphael-multimodal/venv/` — Isolated Python venv (faster-whisper, piper-tts, FastAPI, uvicorn, onnxruntime, soundfile, numpy)

Models are stored at `/opt/models/`:

- `/opt/models/qwen2.5-vl-7b/` — GGUF + mmproj files

### Python Environment

A dedicated virtualenv at `/opt/raphael-multimodal/venv` isolates all sidecar dependencies from the system Python. Packages installed include `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `piper-tts`, `onnxruntime`, `soundfile`, and `numpy`.

### System Dependencies

The playbook installs `ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, and `curl` as system-level prerequisites for audio processing and model downloads.

### Port Map

- **8080** — Core LLM inference (llama-server, Qwen4-35B-A3B)
- **8001** — STT sidecar (faster-whisper, small.en)
- **8880** — TTS sidecar (piper-tts)
- **8082** — Vision model (Qwen2.5-VL-7B, on-demand)

### Data Flow

1. Upstream orchestrator (`ai-master`) routes requests to `agx-orin` based on role tags (`edge-ai-worker`, `tier-2-deep-strategist`).
2. Text generation hits port `8080`; audio transcription hits `8001`; speech synthesis hits `8880`; image/multimodal hits `8082`.
3. All services expose OpenAI-compatible or REST APIs, allowing the orchestrator to treat them as drop-in replacements or specialized endpoints.
4. The `z170n` node (GTX 1080 Ti, running Qwen2.5-Coder-14B on port `8080`) handles code-focused inference, while `agx-orin` handles general reasoning and multimodal tasks — forming a complementary tiered topology.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:35 AM EST.*
