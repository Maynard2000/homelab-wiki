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

The unit runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and sets `LD_LIBRARY_PATH` to `/usr/local/cuda/lib64`.

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** (model `small.en`, int8 quantized). Exposes an OpenAI-compatible `/v1/audio/transcriptions` endpoint on port `8001`. Accepts audio file uploads, writes to a temp file, and returns transcribed text. Lives in `/opt/raphael-multimodal/stt/server.py` inside a dedicated Python venv.

### TTS Sidecar — Text-to-Speech

A FastAPI server using **piper-tts** for neural speech synthesis on port `8880`. Voice model files are stored under `/opt/raphael-multimodal/tts/voices/`. Shares the same Python venv as the STT sidecar.

### Vision Model — Qwen2.5-VL-7B

An on-demand multimodal model served via a second `llama-server` instance on port `8082`. Uses the **Qwen2.5-VL-7B-Instruct-Q4_K_M** GGUF quantization plus a companion **mmproj-F16.gguf** projection file for vision encoding. Models are downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) into `/opt/models/qwen2.5-vl-7b/`.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

Two playbooks manage the Orin:

- **`deploy-agx-llamacpp-qwen4.yml`** — installs the CUDA build of llama.cpp, writes the systemd unit for the core Qwen4-35B server, and configures environment paths.
- **`deploy-orin-multimodal.yml`** — installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`), creates the `/opt/raphael-multimodal` directory tree, builds a Python venv, installs `faster-whisper`, `piper-tts`, `onnxruntime`, and `FastAPI`/`uvicorn`, downloads the vision GGUF files, and writes the STT/TTS server scripts.

### Systemd & Ports

| Service | Unit Dependency | Bind |
|---|---|---|
| llama-server (Qwen4) | `network-online.target`, `jetson-clocks.service` | `0.0.0.0:8080` |
| STT (faster-whisper) | venv + uvicorn | `0.0.0.0:8001` |
| TTS (piper-tts) | venv + uvicorn | `0.0.0.0:8880` |
| Vision (Qwen2.5-VL) | llama-server binary | `0.0.0.0:8082` |

All services restart on failure (`Restart=always`, `RestartSec=5`). The `notify: Restart llama-server` handler in the tune playbook ensures config changes take effect immediately.

### Data Flow

1. **Audio in** → STT sidecar transcribes → text sent to llama-server for reasoning.
2. **Text out** → llama-server generates response → TTS sidecar synthesizes speech.
3. **Image in** → Vision model on `:8082` processes multimodal input → text output fed back to the orchestrator.

All four services share the same physical GPU on the Orin. The `--lazy-mode on` flag on the core server ensures it doesn't consume VRAM until a request arrives, allowing the vision model to load on demand without OOM conflicts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; enables running large models on constrained hardware |
| **KV-cache** | Key-Value Cache | GPU memory storing attention keys/values; quantized to `q8_0` here to fit 35B params in 12 GB |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; all inference on the Orin runs through CUDA |
| **STT** | Speech-to-Text | Converting audio to text — handled by the faster-whisper sidecar |
| **TTS** | Text-to-Speech | Converting text to audio — handled by the piper-tts sidecar |
| **OOM** | Out of Memory | Critical risk on a 12 GB board; mitigated by lazy loading and quantized KV-cache |
| **VRAM** | Video RAM | Onboard GPU memory; the shared resource all four services compete for |
| **MTP** | Multi-Token Prediction | Speculative decoding technique — a draft head predicts 2 tokens ahead to speed generation |
| **GGUF mmproj** | Multimodal Projection | Companion file that encodes image tokens for vision-capable GGUF models |
| **IaC** | Infrastructure as Code | Ansible playbooks make the entire Orin stack reproducible from git |
| **API** | Application Programming Interface | All services expose HTTP APIs (OpenAI-compatible) for programmatic access |
| **venv** | Virtual

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:04 AM EST.*
