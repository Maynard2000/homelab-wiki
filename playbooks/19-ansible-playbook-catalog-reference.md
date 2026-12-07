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

**Key variables:**

| Variable | Value | Purpose |
|---|---|---|
| `sovits_root` | `/opt/gpt-sovits` | Installation root |
| `sovits_venv` | `/opt/gpt-sovits/venv` | Python virtual environment |
| `adapter_dir` | `/opt/raphael-multimodal/tts` | Adapter integration path |
| `gh_proto` / `gh_domain` | `https` / `github.com` | GitHub clone protocol |
| `jp6_wheels_base` | `…/nicolofranceschi/jetson-wheels/releases/download/jp6-cu126` | Prebuilt wheel source |

**Systemd unit:** `gpt-sovits-backend` (referenced in the fine-tuning playbook's stop loop).

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes a GPT-SoVITS v2 model on verified "Great Sage" voice clips, running on the Orin Nano.

**Key actions:**

- **Stops inference services** (`raphael-tts` and `gpt-sovits-backend`) to free the Orin Nano's unified memory for training. This is critical — the Jetson shares RAM between GPU and CPU, so inference processes must be halted before training begins.
- Ensures the training directory exists at `/opt/raphael-tts-dataset/train_sage`, owned by user `maynard`.
- References an isolated clips directory at `/opt/raphael-tts-dataset/isolated` as the source of verified voice samples.

**Key variables:**

| Variable | Value | Purpose |
|---|---|---|
| `sovits_venv` | `/opt/gpt-sovits/venv` | Python venv for training |
| `train_dir` | `/opt/raphael-tts-dataset/train_sage` | Training output directory |
| `iso_dir` | `/opt/raphael-tts-dataset/isolated` | Source of isolated voice clips |

**Ownership note:** This playbook uses `maynard` as the file owner (not `raphael_user`), indicating a distinct user context for training operations.

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes for audio harvesting pipelines.

**Key actions:**

- Creates a directory tree under `{{ dataset_dir }}` with the following structure:

```
{{ dataset_dir }}/
├── raw/       # Raw audio captures
└── wavs/      # Processed WAV files
```

- All directories are owned by `{{ raphael_user }}` with mode `0755`.

This playbook is purely structural — it prepares the filesystem for downstream harvesting and processing steps but does not install software or start services.

---

## How It All Wires Together

### Data Flow

```
Worker Nodes                    Orin Nano
─────────────                   ─────────
harvester playbook              deploy-gpt-sovits.yml
  → creates raw/ wavs/            → installs GPT-SoVITS + CUDA deps
  → audio captured                  → serves via gpt-sovits-backend
       │                                ▲
       ▼                                │
  clips transferred ──────────► finetune-gpt-sovits.yml
                                   → stops inference services
                                   → trains on train_sage/
                                   → outputs fine-tuned model
```

### Service Lifecycle on Orin Nano

1. **Deploy phase:** `deploy-gpt-sovits.yml` installs everything and starts `gpt-sovits-backend`.
2. **Idle/inference phase:** Both `raphael-tts` (Piper) and `gpt-sovits-backend` run, serving TTS requests.
3. **Training phase:** `finetune-gpt-sovits.yml` stops both services, runs training, then services must be manually restarted (or re-deployed).

### Port Summary

| Service | Port | Protocol | Health Check |
|---|---|---|---|
| `raphael-tts` (Piper) | `8880` | HTTP | `GET /health` → 200 |
| `gpt-sovits-backend` | *(not specified in snippets)* | — | — |

### Privilege Model

All playbooks run with `become: true` (root escalation). File ownership varies:

- **`raphael_user`** — used by the TTS deploy and harvester playbooks for service-owned files.
- **`maynard`** — used by the fine-tuning playbook for training data directories.

---

## Quick Reference: Running Order

For a full environment build from scratch:

1. `deploy_raphael_harvester.yml` — prepare worker node storage
2. `deploy_raphael_tts_ubuntu.yml` — bring up Piper TTS on Ubuntu nodes
3. `deploy-gpt-sovits.yml` — install GPT-SoVITS on Orin Nano
4. `finetune-gpt-sovits.yml` — train custom voice model (run after clips are harvested and transferred)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 03:29 PM EST.*
