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

**What it does:** Deploys a suite of multimodal sidecar services — Speech-to-Text (STT), Text-to-Speech (TTS), and an on-demand Vision model — on the AGX Orin node.

**Target:** `agx-orin` (runs with `become: true` for root-level tasks)

**Key variables:**

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`
- `stt_port`: `8001`
- `tts_port`: `8880`
- `vision_port`: `8082`

**Key actions:**

- **System dependencies:** Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, and `curl` via apt.
- **Directory structure:** Creates `/opt/raphael-multimodal`, `/opt/raphael-multimodal/stt`, and related subdirectories owned by user `maynard` (group `maynard`, mode `0755`).
- **Vision sidecar (`raphael-vision.service`):** Deploys a systemd unit that runs Qwen2.5-VL-7B via `llama-server`:
  - **Model:** `Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf`
  - **Multimodal projector:** `mmproj-F16.gguf`
  - **Flags:** `-ngl 99` (full GPU offload), `-c 8192` context, `-ctk q8_0 -ctv q8_0` (quantized KV cache), `-fa on` (flash attention)
  - **Socket activation:** Requires `raphael-vision.socket` (starts on demand)
  - **Runtime cap:** `RuntimeMaxSec=3600` (auto-stops after 1 hour)
  - **Stop timeout:** `TimeoutStopSec=15`
  - **User:** `maynard`
  - **Install:** `WantedBy=multi-user.target`
- Reloads systemd after unit file deployment.

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` instance running a 32B parameter model on the AGX Orin. This is the primary LLM inference endpoint for the homelab.

**Target:** AGX Orin

**Key actions:**

- Compiles `llama.cpp` with CUDA support on-device.
- Deploys the resulting `llama-server` binary to `/opt/llama.cpp/build/bin/`.
- Configures and starts the server for 32B model inference.

---

### 4. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 text-to-speech engine on the `orin-nano` node. This provides higher-quality voice synthesis compared to the Piper-based TTS, using deep learning models trained on custom voice data.

---

### 5. `finetune-gpt-sovits.yml`

**What it does:** Orchestrates fine-tuning of GPT-SoVITS v2 on custom voice clips on the `orin-nano` node. This allows cloning or adapting the TTS voice to new speakers or styles by training on provided audio samples.

---

### 6. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data, audio samples, or other artifacts gathered during homelab operations.

---

## Service Port Map

| Service | Port | Node |
|---|---|---|
| Piper TTS (`raphael-tts`) | `8880` | Ubuntu nodes |
| STT sidecar | `8001` | `agx-orin` |
| TTS sidecar | `8880` | `agx-orin` |
| Vision sidecar (`raphael-vision`) | `8082` | `agx-orin` |

---

## Deployment Patterns

All playbooks follow consistent conventions:

- **Idempotency:** Each playbook uses `ansible.builtin.copy`, `ansible.builtin.file`, and `ansible.builtin.systemd` modules to ensure repeated runs converge to the desired state without side effects.
- **Privilege escalation:** Playbooks targeting system-level paths use `become: true`.
- **Systemd integration:** Services are installed as systemd units with `WantedBy=multi-user.target`, ensuring automatic startup on boot.
- **Health verification:** Post-deployment tasks poll health endpoints (e.g., `http://localhost:8880/health`) with retry logic to confirm service availability before declaring success.
- **Ownership:** Files and directories are assigned to the appropriate service user (`raphael_user` on Ubuntu nodes, `maynard` on Orin nodes) with restrictive permissions.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 04:03 PM EST.*
