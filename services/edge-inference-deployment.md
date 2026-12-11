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

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and auto-restarts after 5 seconds on failure.

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** with the `small.en` model at `int8` precision. It exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`, accepting audio file uploads and returning transcribed text. A `/health` endpoint is available for monitoring.

### TTS Sidecar — Text-to-Speech

A **piper-tts** server on port `8880` for speech synthesis. Voices are stored under `/opt/raphael-multimodal/tts/voices/`. Runs inside the same isolated Python venv as the STT sidecar.

### Vision Model — On-Demand Multimodal

**Qwen2.5-VL-7B-Instruct** (Q4_K_M quantization) with its `mmproj-F16.gguf` projection file, served on port `8082`. This enables image understanding and multimodal reasoning at the edge. Models are downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the llama.cpp build, writes the systemd unit for the core LLM server, and configures model paths and bind addresses via variables.
- **`deploy-orin-multimodal.yml`** — installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates an isolated Python venv at `/opt/raphael-multimodal/venv`, installs `faster-whisper`, `piper-tts`, `FastAPI`, `uvicorn`, and `onnxruntime`, downloads the vision model GGUF files, and writes the STT/TTS server scripts.

### Directory Layout

- `/opt/llama.cpp/build/bin/llama-server` — core inference binary
- `/opt/raphael-multimodal/` — multimodal sidecar root
- `/opt/raphael-multimodal/stt/server.py` — STT FastAPI app
- `/opt/raphael-multimodal/tts/` — TTS app and voices
- `/opt/models/qwen2.5-vl-7b/` — vision model GGUF files

### Data Flow

1. **Audio input** → STT sidecar (`:8001`) transcribes to text
2. **Text** → llama-server (`:8080`) generates LLM response
3. **Response text** → TTS sidecar (`:8880`) synthesizes speech output
4. **Image input** → Vision model (`:8082`) provides multimodal understanding

All services expose OpenAI-compatible or REST APIs, allowing upstream orchestrators to route requests without custom client code.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; enables llama.cpp to offload all layers to the Orin's GPU |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp for efficient loading |
| **KV-cache** | Key-Value Cache | Stores attention key/value tensors during inference; quantized here to `q8_0` to save memory |
| **STT** | Speech-to-Text | Converts audio to text; handled by the faster-whisper sidecar |
| **TTS** | Text-to-Speech | Converts text to audio output; handled by piper-tts |
| **MTP** | Multi-Token Prediction | Speculative decoding technique where a draft head predicts multiple tokens ahead |
| **IaC** | Infrastructure as Code | Ansible playbooks define the entire Orin setup declaratively |
| **API** | Application Programming Interface | All services expose HTTP APIs for programmatic access |
| **GGML** | GGML Machine Learning Library | The underlying tensor library in llama.cpp that GGUF models use |
| **ONNX** | Open Neural Network Exchange | Runtime used by piper-tts for efficient model inference |
| **eMMC** | Embedded MultiMediaCard | The Orin's 128 GB onboard storage for models and binaries |
| **TPU** | Tensor Processing Unit | The Orin's dedicated AI accelerator hardware |
| **FFMPEG** | Fast Forward MPEG | Audio/video processing library required by the STT sidecar |
| **Venv** | Virtual Environment | Isolated Python environment preventing dependency conflicts between sidecars |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:31 AM EST.*
