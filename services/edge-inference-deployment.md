# Edge Inference Deployment Patterns

## Overview

The **agx-orin** node — an NVIDIA Jetson AGX Orin with 12 GB DDR4, 128 GB eMMC, and an onboard Tensor Processing Unit — serves as the edge AI worker in a tiered inference topology spanning three machines. This page documents what runs on the Orin, why each component exists, and how Ansible playbooks wire them together.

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

The server runs inside an isolated Python venv at `/opt/raphael-multimodal/venv`, managed by `uvicorn`.

### TTS Sidecar — Text-to-Speech

A FastAPI server wrapping **piper-tts** for low-latency speech synthesis. Voice model files live under `/opt/raphael-multimodal/tts/voices/`. Shares the same venv and deployment playbook as the STT sidecar.

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B-Instruct** (quantized to `Q4_K_M`) with its `mmproj-F16` projection file, served via `llama-server` on port `8082`. Models are downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`. This enables image understanding and multimodal prompts on the edge.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Scope |
|---|---|---|
| `deploy-orin-llm.yml` | `agx-orin` | Core llama-server + Qwen4 model |
| `deploy-orin-multimodal.yml` | `agx-orin` | STT, TTS, Vision sidecars |

Both playbooks run with `become: true` (root privileges) and target the `agx-orin` host group defined in the homelab-iac inventory.

### Directory Layout

- `/opt/raphael-multimodal/` — root for all sidecar code
  - `stt/server.py` — STT FastAPI app
  - `tts/` — TTS app + voice models
  - `venv/` — shared Python virtualenv
- `/opt/models/` — model weights
  - `qwen2.5-vl-7b/` — GGUF + mmproj files
- `/opt/llama.cpp/build/bin/llama-server` — shared binary

### Dependency Chain

The `deploy-orin-multimodal.yml` playbook performs these steps in order:

1. **System packages** — installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
2. **Directory structure** — creates `/opt/raphael-multimodal/{stt,tts,tts/voices}` and `/opt/models/qwen2.5-vl-7b` owned by `maynard`
3. **Python venv** — creates isolated venv, installs `fastapi`, `uvicorn`, `faster-whisper`, `piper-tts`, `onnxruntime`, `soundfile`, `numpy`
4. **Model download** — fetches Qwen2.5-VL-7B GGUF and mmproj from Hugging Face (idempotent — skips if file exists and exceeds 1 MB)
5. **Service scripts** — writes STT and TTS server code, vision launch config

### Port Map

- **8080** — primary LLM (llama-server, Qwen4-35B-A3B)
- **8001** — STT (faster-whisper, small.en)
- **8880** — TTS (piper-tts)
- **8082** — Vision (llama-server, Qwen2.5-VL-7B)

All services bind to `0.0.0.0`, making them reachable from other cluster nodes (`ai-master`, `z170n`) over the local network. The tiered topology routes requests: `ai-master` handles orchestration, `z170n` (GTX 1080 Ti) provides fast-tactician inference, and `agx-orin` serves as the deep-strategist and multimodal edge worker.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 09:45 PM EST.*
