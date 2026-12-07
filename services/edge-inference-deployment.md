# Edge Inference Deployment Patterns

## Overview

The **agx-orin** node — an NVIDIA Jetson AGX Orin — serves as the edge AI worker in a tiered inference topology spanning three machines: `ai-master`, `z170n`, and `agx-orin`. This page documents what runs on the Orin, why each component exists, and how Ansible playbooks wire them together.

---

## 1. What Is Installed and Configured

| Component | Purpose | Port | Status |
|---|---|---|---|
| **llama-server** (CUDA) | LLM inference — Qwen4-35B-A3B | `8080` | Enabled, running |
| **STT Sidecar** (faster-whisper) | Speech-to-text via Whisper `small.en` | `8001` | Deployed via playbook |
| **TTS Sidecar** (piper-tts) | Text-to-speech synthesis | `8880` | Deployed via playbook |
| **Vision Model** (Qwen2.5-VL-7B) | On-demand image/multimodal inference | `8082` | Deployed, on-demand |
| **GPT-SoVITS** | Voice cloning TTS (FP16, CUDA) | — | Deployed via playbook |

The node's roles are formally defined in `profile_infra.yaml` as **tier-2-deep-strategist** and **edge-ai-worker**, with **vision-inference** and **ml-offload** flagged as future capabilities. The node is part of active project **PRJ-001 (Homelab AI Cluster)**, owned by `maynard`, status `in_progress`.

---

## 2. What Each Service Does

### llama-server — Core LLM Inference

The primary service. A CUDA-accelerated `llama.cpp` server running the **Qwen4-35B-A3B** model (quantized to `UD-IQ4_XS`, split across two GGUF shards). It binds to `0.0.0.0:8080` with a 32,768-token context window, exposing an OpenAI-compatible API. This is the workhorse for text generation on the edge node.

**Deployed by:** `deploy-agx-llamacpp-qwen4.yml`

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** with the `small.en` model at `int8` precision. It exposes:

- `GET /health` — liveness check
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

Audio files are uploaded, written to a temp file, and transcribed. Runs on port **8001** inside an isolated Python venv.

**Deployed by:** `deploy-orin-multimodal.yml`

### TTS Sidecar — Text-to-Speech

A companion FastAPI service using **piper-tts** for speech synthesis on port **8880**. Voices are stored under `/opt/raphael-multimodal/tts/voices/`. Shares the same Python venv as the STT sidecar.

**Deployed by:** `deploy-orin-multimodal.yml`

### Vision Model — Qwen2.5-VL-7B (On-Demand)

A multimodal vision-language model served via `llama-server` on port **8082**. The playbook downloads two files from Hugging Face:

- `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf` — the quantized model
- `mmproj-F16.gguf` — the multimodal projection layer

These are stored under `/opt/models/qwen2.5-vl-7b/`. The service is started on-demand rather than running continuously.

**Deployed by:** `deploy-orin-multimodal.yml`

### GPT-SoVITS — Voice Cloning

A voice-cloning TTS system running in FP16 on CUDA. The playbook writes an inference config (`tts_infer.yaml`) specifying pretrained model paths for BERT, HuBERT, and VITS weights under the `sovits_root` directory.

**Deployed by:** `deploy-gpt-sovits.yml`

---

## 3. How It Is Deployed and Wired Together

### Directory Layout

All services share a common filesystem structure on the Orin:

| Path | Contents |
|---|---|
| `/opt/llama.cpp/` | Built llama.cpp binaries |
| `/opt/models/` | All model weights (GGUF files) |
| `/opt/models/UD-IQ4_XS/` | Qwen4-35B-A3B shards |
| `/opt/models/qwen2.5-vl-7b/` | Vision model + mmproj |
| `/opt/raphael-multimodal/` | STT/TTS sidecars root |
| `/opt/raphael-multimodal/venv/` | Shared Python virtualenv |
| `/opt/raphael-multimodal/stt/` | STT server code |
| `/opt/raphael-multimodal/tts/` | TTS server code + voices |

### Playbook Execution Flow

Three Ansible playbooks target `hosts: agx-orin` with `become: true`:

1. **`deploy-agx-llamacpp-qwen4.yml`** — Sets up `/opt/llama.cpp`, ensures model directory ownership is `maynard`, and configures the core llama-server on port `8080` with 32K context.

2. **`deploy-orin-multimodal.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the multimodal directory tree, builds a Python venv, installs `faster-whisper`, `piper-tts`, `FastAPI`, `uvicorn`, and `onnxruntime`, downloads the Qwen2.5-VL-7B GGUF files from Hugging Face, and writes the STT/TTS server scripts.

3. **`deploy-gpt-sovits.yml`** — Writes the FP16 inference configuration for GPT-SoVITS voice cloning.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8080` | llama-server (Qwen4-35B-A3B) | HTTP (OpenAI-compat) |
| `8082` | llama-server (Qwen2.5-VL-7B, on-demand) | HTTP (OpenAI-compat) |
| `8001` | STT Sidecar (faster-whisper) | HTTP (FastAPI) |
| `8880` | TTS Sidecar (piper-tts) | HTTP (FastAPI) |

### Service Management

The core llama-server runs as a systemd unit (`llama-server.service`, state: `enabled`). The multimodal sidecars are deployed as Python processes within the shared venv. The vision model is started on-demand rather than as a persistent service.

### Data Flow

```
User Request → ai-master / z170n (tier-1)
                    ↓
              agx-orin:8080 (llama-server, text generation)
              agx-orin:8082 (vision model, on-demand)
              agx-orin:8001 (STT, audio → text)
              agx-orin:8880 (TTS, text → audio)
```

The Orin sits at the edge of the inference hierarchy, handling specialized workloads (multimodal, speech) that the tier-1 nodes delegate to it. All services expose OpenAI-compatible endpoints, making them interchangeable from the client perspective.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:31 PM EST.*
