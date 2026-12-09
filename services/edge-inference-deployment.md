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

### Vision Model — Qwen2.5-VL-7B

An on-demand multimodal model (image + text understanding) served via a second `llama-server` instance on port `8082`. The GGUF weights (`Q4_K_M` quantization) and the `mmproj-F16.gguf` projection file are downloaded from HuggingFace (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks target `agx-orin`:

| Playbook | Scope |
|---|---|
| `deploy-orin-llm.yml` | Core llama-server + Qwen4-35B model |
| `deploy-orin-multimodal.yml` | STT, TTS, Vision sidecars |

### Directory Layout

All multimodal components live under a single root:

- `/opt/raphael-multimodal/` — application code
  - `stt/server.py` — FastAPI STT server
  - `tts/` — TTS scripts and voice models
  - `venv/` — shared Python virtualenv
- `/opt/models/qwen2.5-vl-7b/` — vision model GGUF files
- `/opt/llama.cpp/build/bin/llama-server` — shared llama.cpp binary

### System Dependencies

The `deploy-orin-multimodal.yml` playbook installs:

- `python3-venv`, `python3-pip` — Python packaging
- `ffmpeg`, `libsndfile1` — audio I/O for STT/TTS
- `curl` — model downloads

Python packages (installed into the venv): `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `piper-tts`, `onnxruntime`, `soundfile`, `numpy`.

### Port Map

- **8080** — Primary LLM (Qwen4-35B-A3B)
- **8082** — Vision LLM (Qwen2.5-VL-7B)
- **8001** — STT (faster-whisper)
- **8880** — TTS (piper-tts)

### Relationship to z170n

The `z170n` node runs a separate `llama.cpp` instance on port `8080` serving **Qwen2.5-Coder-14B-Instruct** (Q4_K_M) with a 24,576-token context on a GTX 1080 Ti. It is deployed by `z170n.yml` and acts as the code-specialist node, while `agx-orin` handles general reasoning and multimodal tasks. Both nodes are managed under the same `ai-stack` directory convention (`/home/maynard/ai-stack/`) and user (`maynard`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:53 AM EST.*
