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
- `--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0` — sampling parameters

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and auto-restarts on failure with a 5-second cooldown.

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** (Whisper `small.en`, int8 quantized). It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`. Audio files are uploaded, written to a temp file, and transcribed. A `/health` endpoint confirms model readiness.

### TTS Sidecar — Text-to-Speech

A FastAPI server using **piper-tts** for low-latency speech synthesis on port `8880`. Voice model files are stored under `/opt/raphael-multimodal/tts/voices/`.

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B-Instruct** (Q4_K_M quantization) with its `mmproj-F16.gguf` projection file, served via `llama-server` on port `8082`. This enables image understanding and visual Q&A at the edge. The model is downloaded from HuggingFace (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) by the deploy playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two primary playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the llama.cpp binary, writes the systemd unit for the core LLM server, and configures environment variables (`CUDA` paths, `LD_LIBRARY_PATH`).
- **`deploy-orin-multimodal.yml`** — installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `piper-tts`, `onnxruntime`, and `FastAPI`, downloads the Qwen2.5-VL-7B GGUF + mmproj files, and writes the STT/TTS server scripts.

### Directory Layout

- `/opt/llama.cpp/build/bin/llama-server` — the CUDA inference binary
- `/opt/models/` — GGUF model files (Qwen4-35B shards, Qwen2.5-VL-7B)
- `/opt/raphael-multimodal/` — STT/TTS sidecar code, venv, and voice data

### Data Flow

1. Upstream orchestrator sends requests to `agx-orin:8080` (LLM), `:8001` (STT), `:8880` (TTS), or `:8082` (vision).
2. All services expose OpenAI-compatible or REST APIs, making them drop-in replacements for cloud endpoints.
3. The systemd unit ensures `llama-server` starts after network and clock services are ready, with automatic restart on crash.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **LLM** | Large Language Model | The core workload — Qwen4-35B runs on-device for text generation |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp |
| **KV-cache** | Key-Value Cache | Stores attention keys/values; quantized to `q8_0` to fit 12 GB RAM |
| **STT** | Speech-to-Text | Converts audio to text via faster-whisper sidecar |
| **TTS** | Text-to-Speech | Synthesizes speech from text via piper-tts sidecar |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; all inference is GPU-accelerated |
| **API** | Application Programming Interface | All services expose HTTP APIs for programmatic access |
| **GGUF** | GPT-Generated Unified Format | Model file format enabling efficient local inference |
| **MTP** | Multi-Token Prediction | Speculative decoding technique — draft head predicts 2 tokens ahead |
| **IaC** | Infrastructure as Code | Ansible playbooks declaratively configure the entire node |
| **ONNX** | Open Neural Network Exchange | Runtime used by piper-tts for efficient model inference |
| **eMMC** | embedded MultiMediaCard | The 128 GB onboard flash storage holding models and binaries |
| **TPU** | Tensor Processing Unit | The Orin's onboard AI accelerator for neural network workloads |
| **REST** | Representational State Transfer | The HTTP-based API style used by STT/TTS sidecars |
| **Venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:04 PM EST.*
