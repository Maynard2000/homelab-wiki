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

The service runs as user `maynard`, restarts on failure after 5 seconds, and depends on `network-online.target` and `jetson-clocks.service` (which pins the Orin to maximum clock speeds).

### STT Sidecar — Speech-to-Text

A **FastAPI** server wrapping `faster-whisper` (CTranslate2-based Whisper inference). It loads the `small.en` model at int8 precision and exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`. Audio files are uploaded via multipart form, written to a temp file, and transcribed. A `/health` endpoint confirms readiness.

### TTS Sidecar — Text-to-Speech

A **FastAPI** server using `piper-tts` for neural speech synthesis on port `8880`. Voice model files are stored under `/opt/raphael-multimodal/tts/voices/`. This enables the Orin to produce spoken responses locally.

### Vision Model — Qwen2.5-VL-7B

An on-demand multimodal model served via `llama-server` on port `8082`. The playbook downloads the **Q4_K_M** quantized GGUF weights plus the `mmproj-F16.gguf` projection file (which maps vision encoder embeddings into the LLM's token space). This enables image understanding and visual question answering at the edge.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two primary playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the CUDA build of llama.cpp, writes the systemd unit, and starts the core inference server.
- **`deploy-orin-multimodal.yml`** — installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `piper-tts`, `onnxruntime`, and `FastAPI`, downloads the Qwen2.5-VL-7B GGUF and mmproj files from Hugging Face, and writes the STT/TTS server scripts.

### Directory Layout

- `/opt/llama.cpp/build/bin/llama-server` — the CUDA-compiled binary
- `/opt/models/` — GGUF model files (Qwen4-35B shards, Qwen2.5-VL-7B)
- `/opt/raphael-multimodal/` — STT/TTS server code, venv, and voice models

### Data Flow

1. A client (or upstream orchestrator) sends a text prompt to `agx-orin:8080` (OpenAI-compatible `/v1/chat/completions`).
2. For voice input, audio is POSTed to `agx-orin:8001/v1/audio/transcriptions`, returning text that feeds into the LLM.
3. LLM text output can be sent to `agx-orin:8880` for local speech synthesis.
4. Image+text requests hit `agx-orin:8082` for multimodal reasoning.

All services run under systemd with `Restart=always`, ensuring resilience. The `jetson-clocks.service` dependency guarantees the GPU and CPU are pinned to performance clocks before inference begins.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables efficient loading on edge hardware |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; required for GPU-accelerated inference on the Orin |
| **KV-cache** | Key-Value Cache | Intermediate attention tensors stored during generation; quantized here (`q8_0`) to save memory |
| **STT** | Speech-to-Text | Converts audio input to text for LLM consumption |
| **TTS** | Text-to-Speech | Converts LLM text output to spoken audio |
| **MTP** | Multi-Token Prediction | Speculative decoding technique where a draft head predicts multiple tokens ahead |
| **GGUF mmproj** | Multimodal Projection | A companion file that maps vision encoder outputs into the LLM's embedding space |
| **INT8** | 8-bit Integer Quantization | Reduces model precision to save memory and speed inference on constrained hardware |
| **GGUF Q4_K_M** | 4-bit K-quant Medium | A balanced quantization level offering good quality-to-size ratio |
| **FastAPI** | — | Lightweight Python web framework used to serve STT/TTS endpoints |
| **ONNX** | Open Neural Network Exchange | Runtime format for portable ML models; used by piper-tts |
| **mmap** | Memory-Mapped I/O | Loading strategy where the OS maps model file pages on demand, reducing startup time |
| **IaC** | Infrastructure as Code | Ansible playbooks that declaratively configure the Orin node |
| **eMMC** | Embedded MultiMediaCard | The Orin's onboard flash storage (128 GB) where models and binaries reside |
| **TPU** | Tensor Processing Unit | The Orin's onboard AI accelerator used for GPU inference workloads |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:35 PM EST.*
