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
- `--spec-type draft-mtp --spec-draft-n-max 2` — speculative decoding with a draft multi-token-prediction head (2 draft tokens per step)
- `--parallel 1 --slots` — single-slot parallelism
- `--temp 1.0 --top-p 0.95 --top-k 20 --min-p 0.0` — sampling parameters

**Deployed by:** `deploy-agx-llamacpp-qwen4.yml` (primary) and `tune-agx-architect.yml` (architect variant with identical flags).

### STT Sidecar — Speech-to-Text

A FastAPI server wrapping **faster-whisper** with the `small.en` model at `int8` precision. It exposes two endpoints:

- `GET /health` — liveness probe returning model name
- `POST /v1/audio/transcriptions` — OpenAI-compatible transcription endpoint accepting audio file uploads

Runs inside an isolated Python venv at `/opt/raphael-multimodal/venv`.

### TTS Sidecar — Text-to-Speech

A FastAPI server wrapping **piper-tts** for low-latency speech synthesis. Voices are stored under `/opt/raphael-multimodal/tts/voices/`. Exposed on port `8880`.

### Vision Model — Qwen2.5-VL-7B

An on-demand multimodal model served via `llama-server` on port `8082`. Uses the **Q4_K_M** quantized GGUF with a companion **mmproj-F16** projection file for vision encoding. Downloaded from Hugging Face (`unsloth/Qwen2.5-VL-7B-Instruct-GGUF`) by the multimodal playbook.

---

## 3. How It Is Deployed and Wired Together

### Ansible Playbooks

| Playbook | Target | Role |
|---|---|---|
| `deploy-agx-llamacpp-qwen4.yml` | `agx-orin` | Core LLM server + systemd unit |
| `tune-agx-architect.yml` | `agx-orin` | Architect variant of LLM unit |
| `deploy-orin-multimodal.yml` | `agx-orin` | STT, TTS, vision sidecars |

### Systemd Unit Details

The LLM server runs as a systemd service under user `maynard`:

- **After:** `network-online.target`, `jetson-clocks.service` (ensures GPU clocks are pinned before inference starts)
- **Environment:** `PATH` includes `/usr/local/cuda/bin`; `LD_LIBRARY_PATH` set to `/usr/local/cuda/lib64`
- **Restart policy:** `Restart=always`, `RestartSec=5`
- **WantedBy:** `multi-user.target`

### Directory Layout

- `/opt/llama.cpp/build/bin/llama-server` — compiled CUDA binary
- `/opt/models/` — GGUF model files (Qwen4-35B shards, Qwen2.5-VL-7B)
- `/opt/raphael-multimodal/` — STT/TTS code, venv, voices
- `/opt/raphael-multimodal/venv/` — isolated Python environment with `faster-whisper`, `piper-tts`, `fastapi`, `uvicorn`, `onnxruntime`, `soundfile`, `numpy`

### Data Flow

1. **Text requests** hit `:8080` → llama-server generates completions via CUDA-accelerated Qwen4-35B.
2. **Audio requests** hit `:8001` → faster-whisper transcribes to text, which can be piped into the LLM.
3. **Text-to-speech requests** hit `:8880` → piper-tts synthesizes audio from LLM output.
4. **Image/multimodal requests** hit `:8082` → Qwen2.5-VL-7B processes vision+text prompts on demand.

All services share the same physical GPU. The `--lazy-mode on` and `--load-mode mmap` flags on the core LLM server allow the vision model to load/unload without evicting the primary model permanently from memory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU programming platform; enables llama.cpp to offload inference to the Orin's GPU |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp for efficient local inference |
| **STT** | Speech-to-Text | Converts audio input to text so the LLM can process voice commands |
| **TTS** | Text-to-Speech | Converts LLM text output back to spoken audio for voice responses |
| **KV-cache** | Key-Value Cache | Stores attention key/value tensors between tokens; quantized here to `q8_0` to save VRAM |
| **MTP** | Multi-Token Prediction | Speculative decoding technique where a draft head predicts multiple tokens ahead, boosting throughput |
| **mmproj** | Multimodal Projection | Companion file that encodes image patches into embeddings the LLM can consume |
| **IaC** | Infrastructure as Code | Ansible playbooks define all services declaratively — no manual SSH configuration |
| **GGUF quantization (Q4_K_M, UD-IQ4_XS)** | — | Quantization schemes that compress model weights to fit in limited VRAM with minimal quality loss |
| **mmap** | Memory-Mapped I/O | Loads model files as memory-mapped regions, allowing the OS to page weights in/out efficiently |
| **Flash Attention

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:47 AM EST.*
