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

### TTS Sidecar — Text-to-Speech

A **piper-tts** server providing speech synthesis. It listens on port `8880` and uses voice models stored under `/opt/raphael-multimodal/tts/voices/`. Like the STT sidecar, it runs in the shared venv.

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B-Instruct** (quantized `Q4_K_M`) with its `mmproj-F16` multimodal projection file. Downloaded from HuggingFace (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`. Served via `llama-server` on port `8082` for image and multimodal tasks.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbook: `deploy-orin-multimodal.yml`

This playbook targets `hosts: agx-orin` with `become: true` and orchestrates the full multimodal stack:

1. **System dependencies** — installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — creates `/opt/raphael-multimodal/{stt,tts,tts/voices}` and `/opt/models/qwen2.5-vl-7b/`, all owned by `maynard`.
3. **Python venv** — isolated virtualenv at `/opt/raphael-multimodal/venv` with packages: `fastapi`, `uvicorn`, `python-multipart`, `faster-whisper`, `piper-tts`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model download** — Python script fetches `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf` and `mmproj-F16.gguf` from HuggingFace (idempotent — skips if file exists and exceeds 1 MB).
5. **Service scripts** — writes `server.py` for STT (and TTS) into the multimodal root, then registers systemd units.

### Key Variables

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `models_dir` | `/opt/models` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |

### Port Map

| Service | Port | Protocol |
|---|---|---|
| llama-server (LLM) | `8080` | HTTP (OpenAI-compat) |
| STT Sidecar | `8001` | HTTP (FastAPI) |
| TTS Sidecar | `8880` | HTTP |
| Vision Model | `8082` | HTTP (OpenAI-compat) |

### Data Flow

- **Text requests** hit `:8080` → llama-server loads Qwen4-35B-A3B from `/opt/models/` → returns completions via OpenAI-compatible `/v1/chat/completions`.
- **Audio uploads** hit `:8001` → faster-whisper transcribes → returns text.
- **Text-to-speech** requests hit `:8880` → piper-tts synthesizes → returns audio.
- **Image/multimodal** requests hit `:8082` → Qwen2.5-VL-7B processes vision+text → returns completions.

All services are systemd-managed, owned by `maynard`, and restart on failure. The `z170n` node (GTX 1080 Ti) handles a separate `llama.cpp` workload configured via `playbooks/z170n.yml`, while `ai-master` orchestrates routing across the tiered topology.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:11 AM EST.*
