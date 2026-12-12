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
- `--parallel 1 --slots --metrics` — single-slot with metrics endpoint
- `--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0` — sampling parameters tuned for creative/strategic output

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service` (to ensure GPU clocks are pinned before inference starts), and auto-restarts on failure with a 5-second delay.

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** (an optimized CTranslate2 implementation of OpenAI's Whisper). It loads the `small.en` model at int8 precision and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`. Audio files are uploaded via multipart form, written to a temp file, and transcribed. A `/health` endpoint confirms readiness.

### TTS Sidecar — Text-to-Speech

A FastAPI server using **piper-tts** for low-latency neural speech synthesis on port `8880`. Voice models are stored under `/opt/raphael-multimodal/tts/voices/`. This enables the Orin to produce spoken responses locally without cloud API calls.

### Vision Model — Qwen2.5-VL-7B

An on-demand multimodal model served via a second `llama-server` instance on port `8082`. The playbook downloads the **Q4_K_M** quantized GGUF weights plus the `mmproj-F16.gguf` projection file (which maps vision encoder outputs into the LLM's embedding space). This allows image understanding — captions, OCR, visual QA — at the edge.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks manage the Orin's services:

- **`deploy-agx-llamacpp-qwen4.yml`** — Deploys the core llama-server systemd unit, sets up the build directory, and configures environment variables (`PATH`, `LD_LIBRARY_PATH` pointing to CUDA).
- **`deploy-orin-multimodal.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`), creates a Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `piper-tts`, `onnxruntime`, and `FastAPI`/`uvicorn`, downloads Qwen2.5-VL-7B weights from Hugging Face, and writes the STT/TTS server scripts.

### Data Flow

```
User Request → Reverse Proxy / API Gateway
  ├─ Text → llama-server :8080 (Qwen4-35B)
  ├─ Audio → STT :8001 → text → llama-server :8080
  ├─ Image → Vision :8082 (Qwen2.5-VL-7B)
  └─ Response text → TTS :8880 → Audio back to user
```

All services share the same physical GPU. The `--lazy-mode on` flag on the main LLM ensures it doesn't consume VRAM until first use, allowing the vision model to load on-demand without OOM conflicts.

### Directory Layout

- `/opt/llama.cpp/build/bin/llama-server` — compiled binary
- `/opt/models/` — GGUF model files (Qwen4-35B shards, Qwen2.5-VL-7B)
- `/opt/raphael-multimodal/` — STT/TTS scripts, venv, voices

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; stores weights + metadata in a single file |
| **KV-cache** | Key-Value Cache | Intermediate attention tensors stored during inference; quantized to `q8_0` here to save VRAM |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; all inference on the Orin runs through CUDA |
| **STT** | Speech-to-Text | Converting audio input into text for the LLM to process |
| **TTS** | Text-to-Speech | Converting LLM text output back into spoken audio at the edge |
| **VRAM** | Video RAM | Onboard GPU memory; the 12 GB DDR4 is shared between CPU and GPU on Jetson |
| **OOM** | Out of Memory | Critical failure mode when multiple models compete for GPU memory |
| **MTP** | Multi-Token Prediction | Speculative decoding technique — a draft head predicts multiple tokens ahead for speed |
| **GGUF mmproj** | Multimodal Projection | Extra file that maps vision encoder embeddings into the LLM's token space |
| **int8** | 8-bit Integer Quantization | Reduces model precision to save memory; used for Whisper STT model |
| **Q4_K_M** | 4-bit K-quant Medium | A balanced quantization scheme for the vision model — good quality/size tradeoff |
| **IaC** | Infrastructure as Code | Ansible playbooks that declaratively configure the Orin — reproducible, version-controlled |
| **API** | Application Programming Interface | The OpenAI-compatible REST endpoints all services expose for programmatic access |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:49 PM EST.*
