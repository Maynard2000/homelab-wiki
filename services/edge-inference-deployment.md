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

**Deployed by:** `deploy-orin-multimodal.yml`

### TTS Sidecar — Text-to-Speech

A **piper-tts** service serving synthesized speech on port `8880`. It shares the same Python venv and directory tree (`/opt/raphael-multimodal/tts/`) as the STT sidecar, with voice model files stored under `tts/voices/`.

**Deployed by:** `deploy-orin-multimodal.yml`

### Vision Model — On-Demand Multimodal Inference

A **Qwen2.5-VL-7B-Instruct** model (quantized `Q4_K_M`) with its multimodal projection file (`mmproj-F16.gguf`), served on port `8082`. Models are downloaded from Hugging Face into `/opt/models/qwen2.5-vl-7b/`. This enables image understanding and visual question-answering at the edge.

**Deployed by:** `deploy-orin-multimodal.yml`

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks target `agx-orin`:

- **`deploy-orin-llm.yml`** — installs `llama.cpp`, downloads the Qwen4-35B-A3B GGUF shards, and configures the CUDA-accelerated server on port `8080`.
- **`deploy-orin-multimodal.yml`** — installs system audio dependencies (`ffmpeg`, `libsndfile1`), creates the `/opt/raphael-multimodal/` directory tree, sets up a Python venv, installs `faster-whisper`, `piper-tts`, `FastAPI`, `uvicorn`, and `onnxruntime`, downloads the Qwen2.5-VL-7B GGUF + mmproj files, and writes the STT/TTS server scripts.

### Directory Layout

| Path | Contents |
|---|---|
| `/opt/raphael-multimodal/` | Root for sidecars |
| `/opt/raphael-multimodal/stt/` | STT server script |
| `/opt/raphael-multimodal/tts/` | TTS server + voices |
| `/opt/raphael-multimodal/venv/` | Isolated Python venv |
| `/opt/models/qwen2.5-vl-7b/` | Vision GGUF + mmproj |

### Data Flow

1. **Text requests** hit `llama-server` on port `8080` — the orchestrator routes prompts here for deep reasoning.
2. **Audio input** is POSTed to the STT sidecar on port `8001`, which transcribes via Whisper and returns text.
3. **Text output** can be sent to the TTS sidecar on port `8880` for spoken responses.
4. **Image/multimodal requests** are routed to the vision model on port `8082` for visual understanding.

### Cluster Context

The `z170n` node (GTX 1080 Ti, CUDA arch `61`) runs **Qwen2.5-Coder-14B-Instruct** (`Q4_K_M`) on port `8080` with a 24,576-token context window, deployed by `z170n.yml`. Together, `z170n` and `agx-orin` form a complementary inference pair — `z170n` handles coding-heavy tasks while `agx-orin` provides edge AI with multimodal capabilities.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:06 PM EST.*
