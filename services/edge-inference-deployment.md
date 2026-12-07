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
- `mmproj-F16.gguf` — the multimodal projector that enables image understanding

This service is **on-demand** — not always running, but launched when image or multimodal tasks arrive.

**Deployed by:** `deploy-orin-multimodal.yml`

### GPT-SoVITS — Voice Cloning

A specialized TTS system for voice cloning, deployed with FP16 CUDA inference. The playbook writes a `tts_infer.yaml` config pointing to pretrained models (chinese-roberta-wwm-ext-large for BERT, chinese-hubert-base for HuBERT, and v2final-pretrained weights for the T2S and VITS stages).

**Deployed by:** `deploy-gpt-sovits.yml`

---

## 3. How It Is Deployed and Wired Together

### Directory Layout

All services live under well-defined paths owned by user `maynard`:

| Path | Contents |
|---|---|
| `/opt/llama.cpp/` | Built llama.cpp binaries |
| `/opt/models/` | All GGUF model files |
| `/opt/models/UD-IQ4_XS/` | Qwen4-35B-A3B shards |
| `/opt/models/qwen2.5-vl-7b/` | Vision model + mmproj |
| `/opt/raphael-multimodal/` | STT/TTS sidecars root |
| `/opt/raphael-multimodal/venv/` | Shared Python venv |
| `/opt/raphael-multimodal/stt/` | STT server code |
| `/opt/raphael-multimodal/tts/` | TTS server code + voices |

### Playbook Execution Flow

Three Ansible playbooks target `hosts: agx-orin` with `become: true`:

1. **`deploy-agx-llamacpp-qwen4.yml`** — Ensures `/opt/models` is owned by `maynard`, then configures and starts `llama-server` pointing at the Qwen4-35B-A3B GGUF entry file (`00001-of-00002.gguf`), binding to `0.0.0.0:8080` with `--ctx-size 32768`.

2. **`deploy-orin-multimodal.yml`** — Installs system dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `curl`), creates the directory tree, builds a Python venv, installs `faster-whisper`, `piper-tts`, `fastapi`, `uvicorn`, `onnxruntime`, `soundfile`, and `numpy`. Downloads the Qwen2.5-VL-7B GGUF and mmproj files from Hugging Face (with a size-check guard to skip re-downloads). Writes the STT and TTS server scripts.

3. **`deploy-gpt-sovits.yml`** — Writes the FP16 inference config for GPT-SoVITS, pointing to pretrained model checkpoints under the repo's `pretrained_models/` directory.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8080` | llama-server (Qwen4-35B-A3B) | HTTP (OpenAI-compat) |
| `8082` | llama-server (Qwen2.5-VL-7B) | HTTP (OpenAI-compat) |
| `8001` | STT Sidecar (faster-whisper) | HTTP (OpenAI-compat) |
| `8880` | TTS Sidecar (piper-tts) | HTTP |

### Systemd and Service Management

The core `llama-server` runs as a systemd unit (`llama-server.service`) with state **enabled** — it starts on boot. The multimodal sidecars are deployed via playbook but managed as services on their respective ports. The vision model on `8082` is flagged as **on-demand** in `profile_infra.yaml`, meaning it is not always running but can be launched when needed.

### Data Flow

```
User Request → ai-master (tier-1) → agx-orin (tier-2)
                                        │
                                        ├─ :8080  → LLM text generation
                                        ├─ :8001  → Audio in → Text out
                                        ├─ :8880  → Text in → Audio out
                                        └─ :8082  → Image+Text → Response
```

The tiered topology means `ai-master` orchestrates and routes requests. The Orin handles heavy local inference (35B parameter model, vision, audio) without sending data off-box, keeping latency low and privacy intact for sensitive workloads.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 01:00 PM EST.*
