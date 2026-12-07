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

**Systemd unit:** `raphael-tts` — enabled and restarted via `daemon_reload: true`.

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
- References an adapter directory at `/opt/raphael-multimodal/tts` for integration with the broader Raphael multimodal stack.

**Key variables:**

| Variable | Value |
|---|---|
| `sovits_root` | `/opt/gpt-sovits` |
| `sovits_venv` | `/opt/gpt-sovits/venv` |
| `adapter_dir` | `/opt/raphael-multimodal/tts` |
| `gh_proto` | `https` |
| `gh_domain` | `github.com` |
| `sovits_repo_url` | `https://github.com/RVC-Boss/GPT-SoVITS.git` |
| `jp6_wheels_base` | `https://github.com/nicolofranceschi/jetson-wheels/releases/download/jp6-cu126` |

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes the GPT-SoVITS v2 model on verified "Great Sage" voice clips, running on the Orin Nano.

**Key actions:**

- **Stops inference services** (`raphael-tts` and `gpt-sovits-backend`) to free the Orin Nano's unified memory for training — a critical step given the shared memory architecture on Jetson devices.
- Ensures the training directory exists at `/opt/raphael-tts-dataset/train_sage` with owner `maynard`, group `maynard`, mode `0755`.
- References an isolated clips directory at `/opt/raphael-tts-dataset/isolated` as the source of verified voice samples.

**Key variables:**

| Variable | Value |
|---|---|
| `sovits_venv` | `/opt/gpt-sovits/venv` |
| `train_dir` | `/opt/raphael-tts-dataset/train_sage` |
| `iso_dir` | `/opt/raphael-tts-dataset/isolated` |

**Services stopped during training:**

- `raphael-tts`
- `gpt-sovits-backend`

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes for audio harvesting pipelines.

**Key actions:**

- Creates a directory tree under `{{ dataset_dir }}` with the following structure:

```
{{ dataset_dir }}/
├── raw/
└── wavs/
```

- All directories are owned by `{{ raphael_user }}`, group `{{ raphael_user }}`, mode `0755`.

---

## How It All Wires Together

```
┌─────────────────────────────────────────────────────────┐
│                    homelab-iac repo                      │
│                                                         │
│  deploy_raphael_tts_ubuntu.yml ──► Ubuntu nodes         │
│       └─ /opt/piper/server.py :8880                     │
│       └─ systemd: raphael-tts                           │
│                                                         │
│  deploy-gpt-sovits.yml ──► orin-nano                    │
│       └─ /opt/gpt-sovits/venv                          │
│       └─ CUDA 12.6 + cuDNN 9                           │
│                                                         │
│  finetune-gpt-sovits.yml ──► orin-nano                  │
│       └─ stops raphael-tts + gpt-sovits-backend         │
│       └─ trains on /opt/raphael-tts-dataset/            │
│                                                         │
│  deploy_raphael_harvester.yml ──► worker nodes          │
│       └─ dataset_dir/{raw,wavs}                         │
└─────────────────────────────────────────────────────────┘
```

**Data flow summary:**

1. **Harvester** playbooks create staging directories (`raw/`, `wavs/`) on worker nodes where audio clips are collected.
2. **Fine-tuning** playbook consumes verified clips from `/opt/raphael-tts-dataset/isolated` and trains on the Orin Nano, stopping inference services to reclaim unified memory.
3. **Deployment** playbooks stand up the inference servers — Piper on Ubuntu (CPU, port 8880) and GPT-SoVITS on the Orin Nano (GPU-accelerated via CUDA 12.6).
4. The `raphael-tts` systemd unit is shared across both the Ubuntu deployment and the fine-tuning playbook, indicating the same service name runs on the Orin Nano after GPT-SoVITS is configured.

---

## Quick Reference: Ports & Paths

| Service | Host | Port | Root Path |
|---|---|---|---|
| Raphael TTS (Piper) | Ubuntu nodes | `8880` | `/opt/piper/` |
| GPT-SoVITS | `orin-nano` | — | `/opt/gpt-sovits/` |
| Training data | `orin-nano` | — | `/opt/raphael-tts-dataset/` |
| Multimodal adapter | `orin-nano` | — | `/opt/raphael-multimodal/tts` |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 12:57 PM EST.*
