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
- Performs a health check by polling `http://localhost:8880/health` (up to 10 retries, 1-second delay) to confirm the service is live.

---

### 2. `deploy-orin-multimodal.yml`

**What it does:** Deploys a suite of multimodal AI sidecar services on the AGX Orin node — covering speech-to-text (STT), text-to-speech (TTS), and on-demand vision inference via Qwen2.5-VL-7B.

**Target:** `agx-orin` (runs with `become: true` for root-level system changes)

**Key variables:**

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`

**Service ports:**

- STT → port `8001`
- TTS → port `8880`
- Vision → port `8082`

**Key actions:**

- **System dependencies:** Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl` via `apt`.
- **Directory structure:** Creates `/opt/raphael-multimodal/` and subdirectories (`stt/`, etc.) owned by user `maynard` with mode `0755`.
- **Vision sidecar (`raphael-vision.service`):** Deploys a systemd service that runs Qwen2.5-VL-7B-Instruct via `llama-server` with the following configuration:
  - Model: `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf`
  - Multimodal projection: `mmproj-F16.gguf`
  - Binds to `0.0.0.0:8082`
  - GPU offload: `-ngl 99` (all layers)
  - Context window: `8192` tokens
  - KV cache quantization: `q8_0` for both keys and values
  - Flash attention enabled (`-fa on`)
  - Runtime cap: `3600` seconds (1 hour)
  - Stop timeout: `15` seconds
  - Socket-activated via `raphael-vision.socket` (starts on first connection)
  - Installed at `/etc/systemd/system/raphael-vision.service` (mode `0644`)
  - Enabled with `WantedBy=multi-user.target`

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` instance running a 32B parameter model on the AGX Orin. This is the primary LLM inference endpoint for the homelab.

**Target:** AGX Orin

**Key actions:**

- Compiles `llama.cpp` with CUDA support on-device.
- Deploys the resulting `llama-server` binary to `/opt/llama.cpp/build/bin/`.
- Configures and runs the 32B model for local LLM inference.

---

### 4. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 text-to-speech engine on the `orin-nano` node. This provides higher-quality, voice-cloned TTS compared to the Piper-based server.

---

### 5. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes a GPT-SoVITS v2 model on the `orin-nano` using custom voice clips. This allows the TTS engine to speak in a specific voice or language style not covered by the base model.

---

### 6. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data harvested across the homelab's services.

---

## Service Port Summary

| Service | Port | Node |
|---|---|---|
| Piper TTS | `8880` | Ubuntu nodes |
| STT Sidecar | `8001` | `agx-orin` |
| TTS Sidecar | `8880` | `agx-orin` |
| Vision (Qwen2.5-VL) | `8082` | `agx-orin` |

---

## Deployment Philosophy

All playbooks follow a consistent pattern:

1. **Idempotent system setup** — install packages, create directories, set ownership.
2. **Artifact deployment** — copy scripts, models, or binaries to their runtime paths.
3. **Systemd integration** — write unit files, reload systemd, enable and start services.
4. **Health verification** — poll a health endpoint to confirm the service is responsive before declaring success.

Running the full playbook suite from a fresh OS install should yield a fully operational homelab with no manual intervention required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:51 AM EST.*
