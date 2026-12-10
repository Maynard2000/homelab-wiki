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

**Target:** `agx-orin` (becomes root via `become: true`)

**Key variables:**

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`
- `stt_port`: `8001`
- `tts_port`: `8880`
- `vision_port`: `8082`

**Key actions:**

- **System dependencies:** Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl` via `apt`.
- **Directory structure:** Creates `/opt/raphael-multimodal` and subdirectories (`stt`, etc.) owned by user `maynard` with mode `0755`.
- **Vision sidecar (`raphael-vision.service`):** Deploys a systemd unit that runs `llama-server` with the Qwen2.5-VL-7B model:
  - **Model:** `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf` (from `/opt/models/qwen2.5-vl-7b/`)
  - **Multimodal projector:** `mmproj-F16.gguf`
  - **Flags:** `-ngl 99` (full GPU offload), `-c 8192` context, `-ctk q8_0` / `-ctv q8_0` KV-cache quantization, `-fa on` (flash attention)
  - **Socket activation:** Requires `raphael-vision.socket` (starts on demand)
  - **Runtime cap:** `RuntimeMaxSec=3600` (auto-stops after 1 hour)
  - **Stop timeout:** `TimeoutStopSec=15`
  - **User:** `maynard`
  - **Install target:** `WantedBy=multi-user.target`
- **Systemd reload:** Runs `systemctl daemon-reload` after unit file deployment.

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` instance running a 32B parameter model on the AGX Orin. This is the primary LLM inference endpoint for the homelab.

**Target:** AGX Orin

**Key actions:**

- Compiles `llama.cpp` with CUDA support on-device.
- Deploys the resulting `llama-server` binary and configures it as a systemd service for the 32B model.

---

### 4. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 text-to-speech engine on the `orin-nano` node. This provides higher-fidelity voice cloning and synthesis compared to the Piper-based TTS.

---

### 5. `finetune-gpt-sovits.yml`

**What it does:** Runs a fine-tuning pipeline for GPT-SoVITS v2 on the `orin-nano`, training the model on custom voice clips to produce a personalized TTS voice.

---

### 6. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes, preparing the filesystem layout for data collection and harvesting pipelines.

---

## Service Port Summary

| Service | Port | Node |
|---|---|---|
| Piper TTS (`raphael-tts`) | `8880` | Ubuntu nodes |
| STT sidecar | `8001` | `agx-orin` |
| TTS sidecar | `8880` | `agx-orin` |
| Vision sidecar (`raphael-vision`) | `8082` | `agx-orin` |

---

## Deployment Philosophy

All playbooks follow a consistent pattern:

1. **Install dependencies** via `apt` or `pip`.
2. **Create directory structures** with correct ownership and permissions.
3. **Copy application artifacts** (scripts, models, unit files) to target paths.
4. **Deploy systemd units** and enable them for boot persistence.
5. **Health-check** services to confirm successful startup before completing the run.

This idempotent approach means any node can be rebuilt from zero by running the relevant playbook — no manual steps required.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 07:11 PM EST.*
