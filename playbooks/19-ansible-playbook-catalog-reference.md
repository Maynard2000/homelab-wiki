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

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`

**Service ports:**

| Service | Port |
|---|---|
| STT | 8001 |
| TTS | 8880 |
| Vision | 8082 |

**Key actions:**

- Installs system audio and build dependencies via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.
- Creates the directory structure under `/opt/raphael-multimodal` (including an `stt` subdirectory), owned by user `maynard`.
- Deploys the **Raphael Vision Sidecar** as a systemd service (`raphael-vision.service`):
  - Runs Qwen2.5-VL-7B via `llama-server` with the model at `/opt/models/qwen2.5-vl-7b/Qwen2.5-VL-7B-Instruct-Q4_K_M.gguf`.
  - Uses a multimodal projection file (`mmproj-F16.gguf`) for vision input.
  - Binds to `0.0.0.0:8082` with all layers offloaded to GPU (`-ngl 99`), 8192-token context, and flash attention enabled (`-fa on`).
  - Uses quantized KV cache (`-ctk q8_0 -ctv q8_0`) to reduce VRAM usage.
  - Configured with `RuntimeMaxSec=3600` (auto-stops after 1 hour) and `TimeoutStopSec=15`.
  - Socket-activated via `raphael-vision.socket` (`Requires=` directive).
  - Installed with mode `0644` and enabled via `WantedBy=multi-user.target`.
- Reloads systemd after unit file deployment.

---

### 3. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B-parameter model on the AGX Orin.

**Target:** AGX Orin

This playbook compiles `llama.cpp` with CUDA support and deploys the resulting `llama-server` binary for large-model inference.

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

All playbooks live in `homelab-iac/playbooks/` and are executed via `ansible-playbook`. They share common patterns:

- **Idempotent file and directory creation** using `ansible.builtin.file` and `ansible.builtin.copy`.
- **Systemd integration** — each long-running service gets a `.service` unit file deployed to `/etc/systemd/system/`, followed by a `systemctl daemon-reload` and `enabled: yes` to ensure boot persistence.
- **Health checks** — deployment playbooks poll a `/health` endpoint after service start to confirm readiness before completing.
- **User isolation** — services run under dedicated users (`raphael_user` on Ubuntu nodes, `maynard` on Orin nodes) rather than root.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 12:57 PM EST.*
