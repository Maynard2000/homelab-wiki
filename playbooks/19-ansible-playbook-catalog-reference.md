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

**What it does:** Deploys three multimodal sidecar services — STT (speech-to-text), TTS (text-to-speech), and an on-demand vision model — on the AGX Orin node.

**Target:** `agx-orin` (runs with `become: true` for root privileges)

**Key variables:**

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `models_dir` | `/opt/models` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |

**Service ports:**

| Service | Port |
|---|---|
| STT | `8001` |
| TTS | `8880` |
| Vision | `8082` |

**Key actions:**

- **System dependencies:** Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl` via `apt`.
- **Directory structure:** Creates `/opt/raphael-multimodal/` and subdirectories (`stt/`, etc.) owned by user `maynard` with mode `0755`.
- **Vision sidecar (`raphael-vision.service`):** Deploys a systemd unit that runs Qwen2.5-VL-7B via `llama-server`:
  - **Model:** `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf` from `/opt/models/qwen2.5-vl-7b/`
  - **Multimodal projector:** `mmproj-F16.gguf`
  - **Inference flags:** `-ngl 99` (full GPU offload), context length `8192`, KV-cache quantized to `q8_0`, flash attention enabled (`-fa on`)
  - **Socket activation:** Requires `raphael-vision.socket` (starts on demand)
  - **Safety limits:** `TimeoutStopSec=15`, `RuntimeMaxSec=3600` (auto-stops after 1 hour)
  - **User:** Runs as `maynard`
- Reloads systemd after unit installation.

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on the AGX Orin. This is the primary LLM inference endpoint for the homelab.

**Target:** AGX Orin

**Key actions:**

- Compiles `llama.cpp` with CUDA support from source.
- Deploys the resulting `llama-server` binary to `/opt/llama.cpp/build/bin/`.
- Configures and runs the 32B model for high-capacity language generation tasks.

---

### 4. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 text-to-speech engine on the `orin-nano` node, providing higher-fidelity voice synthesis compared to the Piper-based TTS.

---

### 5. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes a GPT-SoVITS v2 model on custom voice clips on the `orin-nano` node, enabling personalized voice output.

---

### 6. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes, used by the data harvesting pipeline to collect and organize training or reference data.

---

## How It All Fits Together

The playbooks form a layered deployment strategy:

1. **Base TTS** (`deploy_raphael_tts_ubuntu.yml`) provides lightweight, always-on speech synthesis on Ubuntu nodes via Piper.
2. **Multimodal stack** (`deploy-orin-multimodal.yml`) layers STT, TTS, and vision capabilities on the AGX Orin using `llama-server` and dedicated systemd units with socket activation for on-demand vision inference.
3. **LLM inference** (`deploy-orin-llm.yml`) delivers the heavy 32B model serving capability, also on AGX Orin.
4. **High-fidelity TTS** (`deploy-gpt-sovits.yml` / `finetune-gpt-sovits.yml`) on `orin-nano` offers premium voice cloning and synthesis.
5. **Data pipeline** (`deploy_raphael_harvester.yml`) supports the training data lifecycle across worker nodes.

All services use systemd for lifecycle management, bind to `0.0.0.0` for network accessibility, and are owned by dedicated service users (`maynard` on Orin nodes, `raphael_user` on Ubuntu nodes).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 06:44 AM EST.*
