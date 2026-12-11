# Edge Inference Deployment Patterns

## Overview

The **agx-orin** node — an NVIDIA Jetson AGX Orin with 12 GB DDR4, 128 GB eMMC, and an onboard Tensor Processing Unit — serves as the edge AI worker in a tiered inference topology. This page documents what runs on the Orin, why each component exists, and how Ansible playbooks wire them together.

---

## 1. What Is Installed and Configured

| Component | Purpose | Port |
|---|---|---|
| **llama-server** (CUDA) | LLM inference — Qwen4-35B | `8080` |
| **STT Sidecar** (faster-whisper) | Speech-to-text via Whisper `small.en` | `8001` |
| **TTS Sidecar** (piper-tts) | Text-to-speech synthesis | `8880` |
| **Vision Model** (Qwen2.5-VL-7B) | On-demand image/multimodal inference | `8082` |

The node's roles are formally defined in `profile_user.yaml` as **tier-2-deep-strategist** and **edge-ai-worker**, with **vision-inference** and **ml-offload** flagged as future capabilities. The node is part of active project **PRJ-001 (Homelab AI Cluster)**, owned by `maynard`, status `in_progress`.

---

## 2. What Each Service Does

### llama-server — Core LLM Inference

The primary service. A CUDA-accelerated `llama.cpp` server running the **Qwen4-35B** model (quantized, split across GGUF shards). It binds to `0.0.0.0:8080` with a 32,768-token context window, exposing an OpenAI-compatible API. This is the workhorse for text generation on the edge node.

Key runtime flags from the systemd unit:

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0 -ctv q8_0` — quantized key/value cache tensors
- `-fa on` — flash attention enabled
- `--lazy-mode on` — defer weight loading until first request
- `--load-mode mmap` — memory-mapped model loading
- `--spec-type draft-mtp --spec-draft-n-max 2` — speculative decoding with a draft multi-token prediction head
- `--parallel 1 --slots --metrics` — single-slot, metrics-enabled
- `--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0` — sampling parameters

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and restarts automatically after 5 seconds on failure.

### STT Sidecar — Speech-to-Text

A **FastAPI** server wrapping **faster-whisper** (model `small.en`, int8 quantized). It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`. Audio files are uploaded, written to a temp file, and transcribed. A `/health` endpoint confirms readiness.

### TTS Sidecar — Text-to-Speech

A **piper-tts** server on port `8880` for speech synthesis. Voices are stored under `/opt/raphael-multimodal/tts/voices/`. Runs inside the same Python venv as STT.

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B** (Q4_K_M quantized GGUF + F16 mmproj projection file) served on port `8082` via the same `llama-server` binary. Downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) during deployment. Used for image understanding and multimodal tasks.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the CUDA build of llama.cpp, writes the systemd unit for the core LLM server, and configures model paths.
- **`deploy-orin-multimodal.yml`** — installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates a Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `piper-tts`, `FastAPI`, `uvicorn`, and `onnxruntime`, downloads the vision model, and writes the STT/TTS server scripts.

### Directory Layout

| Path | Contents |
|---|---|
| `/opt/llama.cpp/build/bin/` | llama-server binary |
| `/opt/models/` | GGUF model files |
| `/opt/models/qwen2.5-vl-7b/` | Vision model + mmproj |
| `/opt/raphael-multimodal/` | STT/TTS scripts, venv, voices |

### Data Flow

1. **Text requests** hit `llama-server` on port `8080` → OpenAI-compatible chat completions API.
2. **Audio requests** hit the STT sidecar on port `8001` → transcribed text can be piped into the LLM.
3. **TTS requests** hit port `8880` → LLM output converted to speech.
4. **Image/multimodal requests** hit the vision model on port `8082` → image understanding fed back into reasoning.

All services run as user `maynard`, are managed by systemd (for llama-server) or uvicorn (for sidecars), and are idempotently deployed via Ansible.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables efficient loading on edge hardware |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized to `q8_0` here to save memory on the 12 GB Orin |
| **STT** | Speech-to-Text | Converts audio to text; the faster-whisper sidecar handles this on the edge node |
| **TTS** | Text-to-Speech | Converts text to audio output; piper-tts provides lightweight synthesis |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; all inference on the Orin uses CUDA acceleration |
| **MTP** | Multi-Token Prediction | Speculative decoding technique; a draft head predicts multiple tokens to speed up generation |
| **mmproj** | Multimodal Projection | A small model file that maps image embeddings into the LLM's token space for vision tasks |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire Orin setup declaratively — reproducible, version-controlled |
| **OOM** | Out of Memory | Critical risk on a 12 GB node; quantization (`q8_0` KV-cache, Q4_K_M weights) and mmap loading prevent OOM |
| **API** | Application Programming Interface | All services expose HTTP APIs (OpenAI-compatible) so upstream orchestrators can call them uniformly |
| **GGUF shards** | — | Large models split into multiple files; llama-server loads them sequentially via the entry file |
| **venv** | Virtual Environment | Python isolation; keeps STT/TTS dependencies separate from system packages |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:50 PM EST.*
