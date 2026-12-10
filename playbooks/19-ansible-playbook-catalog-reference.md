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

**What it does:** Deploys three multimodal sidecar services — STT, TTS, and an on-demand vision model — on the AGX Orin node.

**Target:** `agx-orin` (runs with `become: true`)

**Key variables:**

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `models_dir` | `/opt/models` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |

**Service ports:**

- **STT** — port `8001`
- **TTS** — port `8880`
- **Vision** — port `8082`

**Key actions:**

- Installs system audio and build dependencies via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.
- Creates the directory structure under `/opt/raphael-multimodal/` (including an `stt` subdirectory), owned by user `maynard` with mode `0755`.
- Deploys the **Raphael Vision Sidecar** as a systemd service (`raphael-vision.service`, mode `0644`):
  - Runs `llama-server` with the **Qwen2.5-VL-7B-Instruct-Q4_K_M** GGUF model.
  - Uses the multimodal projection file `mmproj-F16.gguf` for vision encoding.
  - Binds to `0.0.0.0` on port `8082`.
  - Offloads all layers to GPU (`-ngl 99`), context length `8192`, KV-cache quantized to `q8_0` for both keys and values, flash-attention enabled (`-fa on`).
  - `TimeoutStopSec=15`, `RuntimeMaxSec=3600` (auto-restarts after 1 hour).
  - Requires `raphael-vision.socket` (socket-activated) and starts after `network.target`.
  - Installed with `WantedBy=multi-user.target`.
- Reloads systemd after unit file deployment.

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` for a 32B-parameter model on the AGX Orin.

**Target:** AGX Orin

This playbook handles the full build pipeline — compiling `llama.cpp` with CUDA support and deploying the resulting `llama-server` binary to `/opt/llama.cpp/build/bin/`.

---

### 4. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 text-to-speech engine on the `orin-nano` node.

---

### 5. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes a GPT-SoVITS v2 model on custom voice clips, also targeting `orin-nano`.

---

### 6. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes, used by the data-harvesting pipeline.

---

## How It All Fits Together

The playbooks form a layered deployment stack:

1. **LLM inference** (`deploy-orin-llm.yml`) builds the core `llama-server` binary on AGX Orin.
2. **Multimodal sidecars** (`deploy-orin-multimodal.yml`) reuse that same `llama-server` binary to spin up the vision model alongside dedicated STT and TTS services.
3. **Lightweight TTS** (`deploy_raphael_tts_ubuntu.yml`) provides a simpler Piper-based alternative on standard Ubuntu nodes.
4. **Voice cloning** (`deploy-gpt-sovits.yml` / `finetune-gpt-sovits.yml`) handles the heavier GPT-SoVITS pipeline on `orin-nano`.
5. **Data staging** (`deploy_raphael_harvester.yml`) prepares directories for training data collection.

All systemd units use `WantedBy=multi-user.target` for boot persistence, and services are owned by dedicated users (`maynard` on AGX Orin, `raphael_user` on Ubuntu nodes) for isolation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:22 PM EST.*
