# Ansible Playbook Catalog Reference

## Overview

This page documents the Ansible playbooks maintained in the `homelab-iac` repository. Each playbook automates the deployment, configuration, and lifecycle management of services across the homelab's nodes. Playbooks are the single source of truth for infrastructure state — running them from scratch should produce a fully operational environment.

---

## Playbook Inventory

| Playbook File | Target Host(s) | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu nodes | Deploys Piper-based TTS HTTP server |
| `deploy-gpt-sovits.yml` | `orin-nano` | Deploys GPT-SoVITS v2/v3 TTS engine |
| `finetune-gpt-sovits.yml` | `orin-nano` | Fine-tunes GPT-SoVITS v2 on voice clips |
| `deploy_raphael_harvester.yml` | Worker node(s) | Creates dataset staging directories |
| `deploy-orin-multimodal.yml` | `agx-orin` | Deploys STT, TTS, and vision sidecars |
| `deploy-orin-llm.yml` | AGX Orin | Builds and deploys CUDA llama-server (32B) |

---

## Playbook Details

### 1. `deploy_raphael_tts_ubuntu.yml`

**What it does:** Deploys a lightweight text-to-speech HTTP server powered by the Piper ONNX inference engine.

**Key actions:**

- Copies a Python server script (`server.py`) into `/opt/piper/` with executable permissions (`0755`), owned by the configured `raphael_user`.
- The server uses `onnxruntime` and `numpy` to run inference against a pre-trained voice model:
  - **Model:** `/opt/piper/voices/en_US-amy-medium.onnx`
  - **Config:** `/opt/piper/voices/en_US-amy-medium.onnx.json`
- Installs and enables a systemd unit (`raphael-tts`) configured with `WantedBy=multi-user.target`, ensuring it starts on boot.
- Performs a health check by polling `http://localhost:8880/health` (up to 10 retries, 1-second delay) to confirm the service is live before declaring success.

**Service port:** `8880`
**Systemd unit:** `raphael-tts`

---

### 2. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full Raphael Multimodal Sidecar stack on the AGX Orin — covering Speech-to-Text (STT), Text-to-Speech (TTS), and on-demand Vision (Qwen2.5-VL-7B).

**Target host:** `agx-orin` (becomes root via `become: true`)

**Key variables:**

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`

**Service ports:**

- STT: `8001`
- TTS: `8880`
- Vision: `8082`

**Key actions:**

- Installs system dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.
- Creates the directory structure under `/opt/raphael-multimodal/` (owned by `maynard`).
- Deploys a **Vision Sidecar** systemd unit (`raphael-vision.service`) that runs Qwen2.5-VL-7B via `llama-server`:
  - Model: `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf`
  - Multimodal projection: `mmproj-F16.gguf`
  - Flags: `-ngl 99` (full GPU offload), `-c 8192` context, `-ctk q8_0`, `-ctv q8_0`, `-fa on` (flash attention)
  - `RuntimeMaxSec=3600` — auto-stops after 1 hour of continuous use
  - `TimeoutStopSec=15`
  - Requires `raphael-vision.socket` for socket activation
  - `WantedBy=multi-user.target`

**Systemd units:** `raphael-vision.service` (socket-activated)

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-enabled `llama-server` running a 32B parameter model on the AGX Orin.

**Target host:** AGX Orin

This playbook handles the full build pipeline for `llama.cpp` with CUDA support, producing the binary at `/opt/llama.cpp/build/bin/llama-server` that other playbooks (like the multimodal sidecar) reference.

---

### 4. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano` for high-quality voice synthesis.

---

### 5. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes GPT-SoVITS v2 on verified Great Sage voice clips stored on `orin-nano`.

---

### 6. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes for audio harvesting pipelines.

---

## Service Port Summary

| Service | Port | Host |
|---|---|---|
| Raphael TTS (Piper) | `8880` | Ubuntu nodes |
| Raphael TTS (Multimodal) | `8880` | `agx-orin` |
| Raphael STT | `8001` | `agx-orin` |
| Raphael Vision (Qwen2.5-VL) | `8082` | `agx-orin` |

---

## How It All Wires Together

1. **`deploy-orin-llm.yml`** builds the `llama-server` binary with CUDA support — this is the inference engine used by both the LLM and vision sidecars.
2. **`deploy-orin-multimodal.yml`** depends on that binary and deploys STT, TTS, and Vision as systemd services on `agx-orin`. The vision service uses socket activation (`raphael-vision.socket`) so it only spins up when a request arrives, conserving GPU resources.
3. **`deploy_raphael_tts_ubuntu.yml`** provides a lighter-weight Piper TTS option for standard Ubuntu nodes that don't need the full multimodal stack.
4. **GPT-SoVITS playbooks** handle the voice cloning/fine-tuning pipeline on `orin-nano`, producing custom voice models that can be served by the TTS engines.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 03:38 AM EST.*
