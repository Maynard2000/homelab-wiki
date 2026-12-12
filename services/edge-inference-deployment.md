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

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and sets `LD_LIBRARY_PATH` to `/usr/local/cuda/lib64` for CUDA runtime resolution.

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** (model `small.en`, int8 quantization). It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`, accepting audio file uploads and returning transcribed text. This lets upstream services send voice input without needing a separate transcription API.

### TTS Sidecar — Text-to-Speech

A **piper-tts** server on port `8880` that converts text to speech audio. Voices are stored under `/opt/raphael-multimodal/tts/voices/`. This enables voice output for assistant responses.

### Vision Model — Multimodal Inference

**Qwen2.5-VL-7B-Instruct** (Q4_K_M quantization) with its `mmproj-F16.gguf` projection file, served on-demand via `llama-server` on port `8082`. This handles image understanding and visual question-answering tasks that the text-only Qwen4-35B cannot process.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the llama.cpp build, writes the systemd unit for the core LLM server, and configures CUDA environment paths.
- **`deploy-orin-multimodal.yml`** — installs system dependencies (`ffmpeg`, `libsndfile1`), creates a Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `piper-tts`, `onnxruntime`, and `FastAPI`, downloads the Qwen2.5-VL-7B GGUF + mmproj from Hugging Face, and writes the STT/TTS server scripts.

### Data Flow

```
User Audio → STT (8001) → Text → llama-server (8080) → Response Text → TTS (8880) → Audio Out
User Image → Vision Model (8082) → Text Description → llama-server (8080) → Final Response
```

All services run under user `maynard` on the Orin. The multimodal stack lives at `/opt/raphael-multimodal/`, models at `/opt/models/`, and the llama.cpp binary at `/opt/llama.cpp/build/bin/llama-server`.

### Recent Changes

- The harness was refactored into a **4-phase state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for safer tool execution.
- `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs.
- Watchdog hardening added 2-stage stall abort, ticket deduplication, and secret redaction.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp for efficient local inference |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; enables GPU-accelerated inference on the Orin |
| **STT** | Speech-to-Text | Converts voice input to text for LLM processing |
| **TTS** | Text-to-Speech | Converts LLM text output to spoken audio |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during generation; quantized here to `q8_0` to save memory |
| **MTP** | Multi-Token Prediction | Speculative decoding technique that drafts multiple tokens ahead for faster generation |
| **mmproj** | Multimodal Projection | A small model that maps image embeddings into the LLM's token space |
| **IaC** | Infrastructure as Code | Ansible playbooks that declaratively configure the Orin |
| **OOM** | Out of Memory | Critical risk on 12 GB DDR4; mitigated by quantization, mmap loading, and lazy-mode |
| **eMMC** | Embedded MultiMediaCard | The Orin's 128 GB onboard flash storage where models and binaries reside |
| **ONNX** | Open Neural Network Exchange | Runtime format used by faster-whisper for efficient CPU/GPU inference |
| **API** | Application Programming Interface | All services expose HTTP APIs (OpenAI-compatible) for programmatic access |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:18 AM EST.*
