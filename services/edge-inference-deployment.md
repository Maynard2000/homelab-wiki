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

The service runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service` (to ensure GPU clocks are pinned before inference starts), and auto-restarts on failure with a 5-second backoff.

### STT Sidecar — Speech-to-Text

A **faster-whisper** server running the `small.en` model at `int8` precision. It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`, accepting audio file uploads and returning transcribed text. Built on FastAPI + Uvicorn, it lives in an isolated Python venv at `/opt/raphael-multimodal/venv`.

### TTS Sidecar — Text-to-Speech

A **piper-tts** server on port `8880` that converts text to speech audio. It uses ONNX Runtime for inference and stores voice models under `/opt/raphael-multimodal/tts/voices/`. Like STT, it runs in the same shared venv.

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B** (Q4_K_M quantization) with its `mmproj-F16.gguf` projection file, served on port `8082`. This handles image understanding and multimodal prompts. The model is downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) and stored at `/opt/models/qwen2.5-vl-7b/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two primary playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the llama.cpp binary, writes the systemd unit, and starts the core inference server.
- **`deploy-orin-multimodal.yml`** — installs system dependencies (`ffmpeg`, `libsndfile1`), creates the venv, installs Python packages (`faster-whisper`, `piper-tts`, `onnxruntime`, `soundfile`), downloads the vision model, and writes the STT/TTS server scripts.

### Data Flow

```
User Request → API Gateway → agx-orin:8080 (llama-server)
                              agx-orin:8001 (STT)
                              agx-orin:8880 (TTS)
                              agx-orin:8082 (Vision)
```

All services bind to `0.0.0.0` on their respective ports, making them reachable from other cluster nodes. The RAG sync pipeline (`sync_rag`) keeps Qdrant vector stores updated on every commit, ensuring the inference context is grounded in current documentation.

### Systemd & Dependencies

The llama-server unit explicitly waits for `jetson-clocks.service` to complete, ensuring the GPU is clocked to maximum performance before any inference requests arrive. The multimodal sidecars run as separate processes managed within the same venv, started via their own service units or process managers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables efficient loading on edge hardware |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized to `q8_0` here to save memory on the 12 GB Orin |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; enables hardware-accelerated inference on the Orin |
| **STT** | Speech-to-Text | Converts audio input to text; the faster-whisper sidecar handles this on-device |
| **TTS** | Text-to-Speech | Converts text output to spoken audio; piper-tts provides low-latency synthesis |
| **MTP** | Multi-Token Prediction | A speculative decoding technique where a draft head predicts multiple tokens ahead, improving throughput |
| **ONNX** | Open Neural Network Exchange | An open model format; piper-tts uses ONNX Runtime for portable, optimized TTS inference |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire Orin setup declaratively — reproducible, version-controlled |
| **RAG** | Retrieval-Augmented Generation | The sync pipeline keeps vector DBs current so inference is grounded in live documentation |
| **GGML** | GGML Machine Learning Library | The underlying tensor library in llama.cpp that GGUF models are built upon |
| **API** | Application Programming Interface | All services expose HTTP APIs (OpenAI-compatible) for programmatic access |
| **eMMC** | Embedded MultiMediaCard | The 128 GB onboard flash storage on the Jetson; models must fit within this budget |
| **TPU** | Tensor Processing Unit | The Orin's dedicated AI accelerator hardware for neural network workloads |
| **FFmpeg** | Fast Forward Motion Picture Experts Group | Audio/video processing library required by the STT pipeline for format conversion |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:16 AM EST.*
