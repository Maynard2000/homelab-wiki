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

The server runs inside an isolated Python venv at `/opt/raphael-multimodal/venv`, installed alongside `uvicorn`, `python-multipart`, `onnxruntime`, `soundfile`, and `numpy`. System-level audio dependencies (`ffmpeg`, `libsndfile1`) are installed via apt.

**Deployed by:** `deploy-orin-multimodal.yml`

### TTS Sidecar — Text-to-Speech

A **piper-tts** service serving synthesized speech on port `8880`. Voice model files are stored under `/opt/raphael-multimodal/tts/voices/`. It shares the same Python venv and multimodal root as the STT sidecar.

**Deployed by:** `deploy-orin-multimodal.yml`

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B-Instruct** (quantized `Q4_K_M`) with its `mmproj-F16.gguf` projection file, served via `llama-server` on port `8082`. Models are downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`. The download task uses a Python URL-assembly pattern with a size guard (skips if file > 1 MB already exists).

**Deployed by:** `deploy-orin-multimodal.yml`

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks target `agx-orin`:

| Playbook | Scope |
|---|---|
| `deploy-orin-llm.yml` | Core llama-server + Qwen4-35B model |
| `deploy-orin-multimodal.yml` | STT, TTS, and Vision sidecars |

Both run with `become: true` (root privileges) and target user `maynard`.

### Directory Layout

- `/opt/raphael-multimodal/` — root for sidecar code, venv, and voices
- `/opt/models/qwen2.5-vl-7b/` — vision model GGUF files
- `/opt/llama.cpp/build/bin/llama-server` — shared llama.cpp binary

### Port Map

- **8080** — primary LLM inference (OpenAI-compatible)
- **8001** — STT transcription API
- **8880** — TTS synthesis API
- **8082** — vision/multimodal inference

### Cluster Context

The `z170n` node (GTX 1080 Ti, CUDA arch `61`) runs `Qwen2.5-Coder-14B-Instruct-Q4_K_M` on port `8080` with a 24,576-token context, deployed via `z170n.yml`. The orchestrator routes between nodes based on task type — coding tasks to `z170n`, deep reasoning and edge workloads to `agx-orin`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:25 PM EST.*
