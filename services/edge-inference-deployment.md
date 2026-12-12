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

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and restarts automatically after 5 seconds on failure.

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** (Whisper `small.en`, int8 quantized). Exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`. Accepts audio file uploads, transcribes them, and returns JSON text. Runs inside a dedicated Python venv at `/opt/raphael-multimodal/venv`.

### TTS Sidecar — Text-to-Speech

A FastAPI server wrapping **piper-tts** for neural speech synthesis on port `8880`. Voice models are stored under `/opt/raphael-multimodal/tts/voices/`. Also runs in the same shared venv.

### Vision Model — Qwen2.5-VL-7B

An on-demand multimodal model served via a second `llama-server` instance on port `8082`. Uses the **Qwen2.5-VL-7B-Instruct-Q4_K_M** GGUF quantization plus a companion `mmproj-F16.gguf` projection file for vision encoding. Models are downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) during playbook execution.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two primary playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the CUDA build of llama.cpp, writes the systemd unit for Qwen4-35B, and configures environment paths (`/usr/local/cuda/bin`, `LD_LIBRARY_PATH`).
- **`deploy-orin-multimodal.yml`** — installs system dependencies (ffmpeg, libsndfile1), creates the `/opt/raphael-multimodal` directory tree, sets up the Python venv, installs pip packages (faster-whisper, piper-tts, FastAPI, uvicorn, onnxruntime), downloads the vision model GGUF files, and writes the STT/TTS server scripts.

A third playbook, **`tune-agx-architect.yml`**, handles runtime tuning and systemd unit management for the architect-tier llama-server instance.

### Data Flow

```
User Request → API Gateway → agx-orin:8080 (llama-server, Qwen4-35B)
                           → agx-orin:8001 (STT, faster-whisper)
                           → agx-orin:8880 (TTS, piper-tts)
                           → agx-orin:8082 (Vision, Qwen2.5-VL-7B)
```

All services bind to `0.0.0.0` on their respective ports, making them reachable from other cluster nodes. The RAG sync pipeline (`sync_rag`) indexes documentation and pushes embeddings to Qdrant on every commit, keeping the knowledge base current for retrieval-augmented generation.

### Systemd & Dependencies

The llama-server unit uses `After=network-online.target jetson-clocks.service` to ensure GPU clocks are pinned before inference begins. The multimodal sidecars run as FastAPI/uvicorn processes within the shared venv, managed separately.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables efficient loading on edge hardware |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized to `q8_0` here to save VRAM |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; required for GPU-accelerated inference on the Orin |
| **STT** | Speech-to-Text | Converts audio to text; handled by the faster-whisper sidecar |
| **TTS** | Text-to-Speech | Converts text to audio; handled by the piper-tts sidecar |
| **MTP** | Multi-Token Prediction | Speculative decoding technique; a draft head predicts multiple tokens to accelerate generation |
| **RAG** | Retrieval-Augmented Generation | Fetches relevant documents before generation; the Orin's output feeds into this pipeline |
| **IaC** | Infrastructure as Code | Ansible playbooks define all Orin configuration declaratively |
| **GGUF mmproj** | Multimodal Projection | Companion file enabling vision encoding in Qwen2.5-VL |
| **eMMC** | embedded MultiMediaCard | The Orin's 128 GB onboard storage; constrains how many models can coexist |
| **TPU** | Tensor Processing Unit | The Orin's onboard AI accelerator; used alongside CUDA for inference |
| **mmap** | Memory-Mapped I/O | Loading strategy that maps model files directly into memory, reducing load time |
| **int8** | 8-bit Integer Quantization | Reduces model precision to save memory; used for the Whisper STT model |
| **ONNX** | Open Neural Network Exchange | Runtime format for cross-platform ML models; used by piper-tts via onnxruntime |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:29 AM EST.*
