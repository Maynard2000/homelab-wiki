# Ansible Playbook Catalog Reference

## Overview

This page documents the Ansible playbooks maintained in the `homelab-iac` repository. Each playbook automates the deployment, configuration, and lifecycle management of services across the homelab's nodes. Playbooks are the single source of truth for infrastructure state — running them from scratch should produce a fully operational environment.

---

## Playbook Inventory

| Playbook File | Target Host(s) | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu nodes | Deploys the Raphael TTS HTTP server (Piper-based) |
| `deploy-gpt-sovits.yml` | `orin-nano` | Deploys the GPT-SoVITS v2/v3 TTS engine |
| `finetune-gpt-sovits.yml` | `orin-nano` | Fine-tunes GPT-SoVITS v2 on verified Great Sage voice clips |
| `deploy_raphael_harvester.yml` | Worker node(s) | Creates dataset staging directories for audio harvesting |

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

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Clones and deploys the GPT-SoVITS v2/v3 TTS engine on the Jetson Orin Nano, including all CUDA-accelerated dependencies.

**Key actions:**

- Installs system-level build and audio libraries via `apt`:
  - Build tools: `git`, `git-lfs`, `cmake`, `build-essential`
  - Math/audio libs: `libopenblas-dev`, `libomp-dev`, `ffmpeg`, `sox`, `libsox-fmt-all`
  - CUDA stack: `cuda-libraries-12-6`, `libcudnn9-cuda-12`, `cuda-cupti-12-6`
- Clones the GPT-SoVITS repository from `https://github.com/RVC-Boss/GPT-SoVITS.git`.
- Pulls JetPack 6 wheels from a custom release (`jp6-cu126`) for CUDA 12.6 compatibility on the Orin Nano.
- Sets up a Python virtual environment at `/opt/gpt-sovits/venv`.
- Configures an adapter directory at `/opt/raphael-multimodal/tts` for integration with the broader multimodal pipeline.

**Key variables:**

| Variable | Value |
|---|---|
| `sovits_root` | `/opt/gpt-sovits` |
| `sovits_venv` | `/opt/gpt-sovits/venv` |
| `adapter_dir` | `/opt/raphael-multimodal/tts` |

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes a GPT-SoVITS v2 model using verified voice clips from the "Great Sage" persona dataset.

**Key actions:**

- **Stops inference services** (`raphael-tts` and `gpt-sovits-backend`) to free the Orin Nano's unified memory for training. This is critical — the Orin Nano shares memory between GPU and CPU, so inference workloads must be paused.
- Ensures the training directory exists at `/opt/raphael-tts-dataset/train_sage` (owned by user `maynard`).
- References an isolated clips directory at `/opt/raphael-tts-dataset/isolated` as the source of verified training audio.

**Operational note:** This playbook is destructive to running services. It should only be run during maintenance windows, and inference services must be manually restarted afterward (or via a companion playbook).

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Prepares the directory structure on worker nodes for audio dataset harvesting.

**Key actions:**

- Creates a staged directory tree under `{{ dataset_dir }}` with subdirectories:
  - `raw/` — for unprocessed audio captures
  - `wavs/` — for normalized WAV files ready for training
- All directories are owned by `{{ raphael_user }}` with mode `0755`.

---

## How It All Fits Together

```
┌─────────────────────────────────────────────────────────┐
│                    homelab-iac repo                      │
│                                                         │
│  deploy_raphael_harvester.yml                           │
│       │                                                 │
│       ▼  (stages raw audio)                            │
│  finetune-gpt-sovits.yml                               │
│       │                                                 │
│       ▼  (produces fine-tuned model)                   │
│  deploy-gpt-sovits.yml  ──── inference engine          │
│  deploy_raphael_tts_ubuntu.yml ── lightweight TTS      │
└─────────────────────────────────────────────────────────┘
```

The harvester collects raw voice data. The fine-tuning playbook trains a custom voice model on that data. The deployment playbooks then stand up the inference servers (either Piper for lightweight CPU inference or GPT-SoVITS for higher-quality GPU inference) to serve synthesized speech via HTTP.

---

## Conventions

- **Privilege escalation:** All playbooks targeting `orin-nano` use `become: true`.
- **Ownership:** Files are owned by either `{{ raphael_user }}` or `maynard` depending on the service context.
- **Idempotency:** Systemd tasks use `daemon_reload: true` and `state: restarted` to ensure clean re-deploys.
- **Health verification:** Deployment playbooks include retry loops against health endpoints before exiting successfully.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:53 PM EST.*
