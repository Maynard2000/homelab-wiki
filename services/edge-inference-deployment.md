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

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and restarts automatically after 5 seconds on failure.

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** (model `small.en`, int8 quantization, device auto-detect). Exposes:

- `GET /health` — liveness probe
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

Accepts audio file uploads, writes to a temp file, runs Whisper inference, returns JSON transcript. Runs inside an isolated Python venv at `/opt/raphael-multimodal/venv`.

### TTS Sidecar — Text-to-Speech

A FastAPI server wrapping **piper-tts** with ONNX runtime. Synthesizes speech from text input. Voices stored under `/opt/raphael-multimodal/tts/voices/`. Shares the same venv as STT.

### Vision Model — Qwen2.5-VL-7B

An on-demand multimodal model (image + text understanding). Deployed as a GGUF quantized model (`Q4_K_M`) with a companion `mmproj-F16.gguf` projection file. Downloaded from HuggingFace (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`. Served via a second `llama-server` instance on port `8082`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks manage the Orin:

| Playbook | Scope |
|---|---|
| `deploy-agx-llamacpp-qwen4.yml` | Core llama-server + systemd unit |
| `deploy-orin-multimodal.yml` | STT, TTS, vision sidecars |

The multimodal playbook:

1. Installs system deps (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`)
2. Creates directory structure under `/opt/raphael-multimodal/` and `/opt/models/`
3. Builds a Python venv and installs `faster-whisper`, `piper-tts`, `fastapi`, `uvicorn`, `onnxruntime`, `soundfile`, `numpy`
4. Downloads Qwen2.5-VL-7B GGUF + mmproj via Python `urllib` (idempotent — skips if file exists and >1 MB)
5. Writes STT/TTS server scripts and systemd units
6. Notifies handlers to restart services on change

### Data Flow

```
User Request → API Gateway → agx-orin:8080 (llama-server)
                              agx-orin:8001 (STT)
                              agx-orin:8880 (TTS)
                              agx-orin:8082 (Vision)
```

All services bind to `0.0.0.0` on their respective ports, making them reachable from other cluster nodes. The core LLM at `8080` is the primary inference path; sidecars handle audio and vision preprocessing/postprocessing.

### Systemd & Dependencies

- `llama-server` unit: `After=network-online.target jetson-clocks.service` — ensures GPU clocks are pinned before model load
- Sidecar units: `After=network.target` — standard network dependency
- All units: `Restart=always`, `RestartSec=5` — self-healing

### Key Paths

- **llama.cpp binary**: `/opt/llama.cpp/build/bin/llama-server`
- **Models**: `/opt/models/` (Qwen4-35B shards, Qwen2.5-VL-7B)
- **Multimodal root**: `/opt/raphael-multimodal/` (STT, TTS, venv)
- **CUDA libs**: `/usr/local/cuda/lib64` (set via `LD_LIBRARY_PATH`)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables efficient loading on edge hardware |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized to `q8_0` here to save VRAM |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; all inference on the Orin runs through CUDA |
| **STT** | Speech-to-Text | Converts audio input to text for LLM consumption |
| **TTS** | Text-to-Speech | Converts LLM text output to audible speech |
| **MTP** | Multi-Token Prediction | Speculative decoding technique — a draft head predicts multiple tokens to speed up generation |
| **MoE** | Mixture of Experts | Architecture pattern where only a subset of model parameters activate per token (relevant to Qwen4-35B's design) |
| **GGML** | GGML Machine Learning Library | The underlying tensor library that llama.cpp builds on |
| **ONNX** | Open Neural Network Exchange | Portable model format used by piper-tts for cross-platform inference |
| **IaC** | Infrastructure as Code | Ansible playbooks here are IaC — the

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:43 PM EST.*
