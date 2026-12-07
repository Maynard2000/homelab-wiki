# Edge Inference Deployment Patterns

## Overview

The **agx-orin** node — an NVIDIA Jetson AGX Orin — serves as the edge AI worker in a tiered inference topology spanning three machines: `ai-master`, `z170n`, and `agx-orin`. This page documents what runs on the Orin, why each component exists, and how Ansible playbooks wire them together.

---

## 1. What Is Installed and Configured

| Component | Purpose | Port | Status |
|---|---|---|---|
| **llama-server** (CUDA) | LLM inference — Qwen4-35B-A3B | `8080` | Enabled, running |
| **STT Sidecar** (faster-whisper) | Speech-to-text via Whisper `small.en` | `8001` | Deployed via playbook |
| **TTS Sidecar** (piper-tts) | Text-to-speech synthesis | `8880` | Deployed via playbook |
| **Vision Model** (Qwen2.5-VL-7B) | On-demand image/multimodal inference | `8082` | Deployed, on-demand |
| **GPT-SoVITS** | Voice cloning TTS (FP16, CUDA) | — | Deployed via playbook |

The node's roles are formally defined in `profile_infra.yaml` as **tier-2-deep-strategist** and **edge-ai-worker**, with **vision-inference** and **ml-offload** flagged as future capabilities.

---

## 2. What Each Service Does

### llama-server — Core LLM Inference

The primary service. A CUDA-accelerated `llama.cpp` server running the **Qwen4-35B-A3B** model (quantized to `UD-IQ4_XS`, split across two GGUF shards). It binds to `0.0.0.0:8080` with a 32,768-token context window, exposing an OpenAI-compatible API. This is the workhorse for text generation on the edge node.

**Deployed by:** `deploy-agx-llamacpp-qwen4.yml`

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** with the `small.en` model at `int8` precision. It exposes:

- `GET /health` — liveness check
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint

Audio files are uploaded, written to a temp file, and transcribed. Runs on port **8001** inside an isolated Python venv.

**Deployed by:** `deploy-orin-multimodal.yml`

### TTS Sidecar — Text-to-Speech

A companion FastAPI service using **piper-tts** for speech synthesis on port **8880**. Voices are stored under `/opt/raphael-multimodal/tts/voices/`. Shares the same Python venv as the STT sidecar.

**Deployed by:** `deploy-orin-multimodal.yml`

### Vision Model — Qwen2.5-VL-7B (On-Demand)

A multimodal vision-language model served via `llama-server` on port **8082**. The playbook downloads two files from Hugging Face:

- `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf` — the quantized model
- `mmproj-F16.gguf` — the multimodal projection layer

This runs **on-demand** rather than as a persistent service, conserving GPU memory on the Orin.

**Deployed by:** `deploy-orin-multimodal.yml`

### GPT-SoVITS — Voice Cloning

A separate TTS pipeline using GPT-SoVITS v2 with CUDA and FP16 inference. Configured with Chinese RoBERTa and HuBERT pretrained models. Deployed to its own root directory with a dedicated `tts_infer.yaml` config.

**Deployed by:** `deploy-gpt-sovits.yml`

---

## 3. How It Is Deployed and Wired Together

### Directory Layout

```
/opt/
├── llama.cpp/
│   └── build/bin/llama-server      # Core LLM binary
├── models/
│   ├── UD-IQ4_XS/
│   │   └── Qwen4-35B-A3B-...gguf   # Primary LLM model
│   └── qwen2.5-vl-7b/
│       ├── Qwen2.5-VL-7B-...gguf   # Vision model
│       └── mmproj-F16.gguf          # Multimodal projection
└── raphael-multimodal/
    ├── venv/                        # Isolated Python environment
    ├── stt/server.py                # Whisper STT server
    ├── tts/voices/                  # Piper voice files
    └── ...
```

### System Dependencies

The multimodal playbook installs system-level packages first: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl`. These support audio processing, model downloads, and the Python runtime.

### Python Environment

All sidecar services (STT, TTS) share a single **isolated venv** at `/opt/raphael-multimodal/venv`. Key packages installed:

| Package | Role |
|---|---|
| `fastapi` + `uvicorn` | HTTP server framework |
| `faster-whisper` | Optimized Whisper inference |
| `piper-tts` | Neural TTS synthesis |
| `onnxruntime` | ONNX model runtime |
| `soundfile`, `numpy` | Audio I/O and numerical ops |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8080` | llama-server (Qwen4-35B) | HTTP (OpenAI-compat) |
| `8082` | llama-server (Qwen2.5-VL-7B) | HTTP (on-demand) |
| `8001` | STT Sidecar (faster-whisper) | HTTP (OpenAI-compat) |
| `8880` | TTS Sidecar (piper-tts) | HTTP |

### Systemd Integration

The primary `llama-server` runs as a **systemd unit** (`llama-server.service`, state: enabled). The multimodal sidecars are deployed as Python processes managed through their respective playbooks.

### Ansible Playbook Flow

1. **`deploy-agx-llamacpp-qwen4.yml`** — Sets up `/opt/llama.cpp`, ensures model ownership (`maynard:maynard`), configures the CUDA build, and starts `llama-server` on port 8080 with 32K context.

2. **`deploy-orin-multimodal.yml`** — Installs system deps, creates the directory tree, builds the venv, installs Python packages, downloads Qwen2.5-VL-7B GGUF files via a Python download script (with size-check guards), then writes and deploys the STT and TTS server scripts.

3. **`deploy-gpt-sovits.yml`** — Writes the FP16 inference config for GPT-SoVITS with CUDA device targeting and v2 pretrained weights.

### Data Flow

```
Client Request
      │
      ▼
  agx-orin:8080 ──► llama-server ──► Qwen4-35B (text generation)
  agx-orin:8001 ──► STT server  ──► faster-whisper (audio → text)
  agx-orin:8880 ──► TTS server  ──► piper-tts (text → audio)
  agx-orin:8082 ──► llama-server ──► Qwen2.5-VL-7B (image + text)
```

All services bind to `0.0.0.0`, making them reachable across the network. The tiered topology means heavier models can be offloaded to `ai-master` or `z170n` while the Orin handles edge-specific workloads like vision inference and real-time audio processing.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:49 PM EST.*
