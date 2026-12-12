# Ansible Playbook Catalog Reference

## Overview

This page documents the Ansible playbooks maintained in the `homelab-iac` repository. Each playbook automates the deployment, configuration, and lifecycle management of services across the homelab's nodes. Playbooks are the single source of truth for infrastructure state — running them from scratch should produce a fully operational environment.

The repository also includes **mutating tools** (e.g., `reset_sandbox`) gated behind a confirmation mechanism, and a **180-second background hang-watchdog** wired into task heartbeats and the ticket engine for resilience. Recent commits have hardened the watchdog with a 2-stage stall abort, added ticket deduplication with max-seq IDs, and introduced secret redaction across the harness. The harness itself now runs a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for every mutating operation.

---

## Playbook Inventory

| Playbook File | Target Host(s) | Purpose |
|---|---|---|
| `deploy_raphael_tts_ubuntu.yml` | Ubuntu nodes | Deploys Piper-based TTS HTTP server |
| `deploy-gpt-sovits.yml` | `orin-nano` | Deploys GPT-SoVITS v2/v3 TTS engine |
| `finetune-gpt-sovits.yml` | `orin-nano` | Fine-tunes GPT-SoVITS v2 on voice clips |
| `deploy_raphael_harvester.yml` | Worker node(s) | Creates dataset staging directories |
| `deploy-orin-multimodal.yml` | `agx-orin` | Deploys STT, TTS, and vision sidecars |
| `deploy-orin-llm.yml` | `agx-orin` | Builds and deploys CUDA llama-server (32B) |
| `nightly-tts-train.yml` | `orin-nano` | Autonomous nightly voice fine-tuning |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Deploys Tier-0 sensory, voice, and core services |

---

## Playbook Details

### 1. `deploy_raphael_tts_ubuntu.yml`

**What it does:** Deploys a Piper-based text-to-speech HTTP server on Ubuntu nodes. This is the lightweight, always-on TTS endpoint for the homelab.

**Key details:**
- Uses the Piper TTS engine (fast, CPU-friendly neural synthesis)
- Exposes an HTTP API for speech generation
- Deployed as a systemd service for automatic restart on failure

---

### 2. `deploy-gpt-sovits.yml`

**Target:** `orin-nano`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on the Orin Nano. This is the higher-quality, voice-cloning TTS backend used when richer vocal output is needed.

**Key details:**
- Installs GPT-SoVITS into `/opt/gpt-sovits/` with a Python virtual environment
- Registers a `gpt-sovits-backend` systemd service
- Also registers `raphael-tts` as the front-facing service that routes requests

---

### 3. `finetune-gpt-sovits.yml`

**Target:** `orin-nano`

**What it does:** Fine-tunes GPT-SoVITS v2 on a curated set of voice clips. This allows the TTS engine to learn and reproduce specific voice characteristics.

**Key details:**
- Requires pre-staged voice training data
- Runs GPU-accelerated training on the Orin Nano
- Outputs updated model weights consumed by the backend service

---

### 4. `deploy_raphael_harvester.yml`

**Target:** Worker node(s)

**What it does:** Creates dataset staging directories used by the harvester pipeline. These directories serve as the landing zone for scraped or collected training data before it is processed and ingested.

---

### 5. `deploy-orin-multimodal.yml`

**Target:** `agx-orin`

**What it does:** Deploys the full multimodal sidecar stack — STT (speech-to-text), TTS (text-to-speech), and an on-demand vision model (Qwen2.5-VL-7B) — on the AGX Orin.

**Key variables and ports:**

| Variable | Value |
|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` |
| `models_dir` | `/opt/models` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `stt_port` | `8001` |
| `tts_port` | `8880` |
| `vision_port` | `8082` |

**What it installs:**
- System audio and build dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Directory structure under `/opt/raphael-multimodal/` with subdirectories for `stt`, `tts`, and vision
- All directories owned by user `maynard` with mode `0755`
- The vision model (Qwen2.5-VL-7B) is served on-demand via `llama-server` on port `8082`

---

### 6. `deploy-orin-llm.yml`

**Target:** `agx-orin`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B-parameter language model on the AGX Orin. This is the primary local LLM inference endpoint.

**Key details:**
- Compiles `llama.cpp` with CUDA support for GPU acceleration
- Serves the model via the `llama-server` binary at `/opt/llama.cpp/build/bin/llama-server`
- Exposes an OpenAI-compatible API for chat and completion requests

---

### 7. `nightly-tts-train.yml`

**Target:** `orin-nano`

**What it does:** Sets up an autonomous nightly voice fine-tuning pipeline. This playbook configures a systemd oneshot service and sudoers rules so the training job can run unattended on a schedule.

**What it installs:**

- **Sudoers rule** at `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`):
  - Grants user `maynard` passwordless `systemctl` start/stop/restart for:
    - `gpt-sovits-backend`
    - `raphael-tts`

- **Systemd service** at `/etc/systemd/system/raphael-tts-nightly-train.service` (mode `0644`):
  - **Description:** "Autonomous Voice & Delivery Optimizer (Orin Nano)"
  - **Type:** `oneshot` (runs once per trigger, not a daemon)
  - **User:** `maynard`
  - **WorkingDirectory:** `{{ train_dir }}`
  - **Environment:** Sets `LD_LIBRARY_PATH` to the GPT-SoVITS venv library path
  - **Ordering:** Starts `After=network.target`

**Data flow:** On each nightly trigger, the service runs the fine-tuning script, which trains on new voice data, updates model weights, then restarts `gpt-sovits-backend` and `raphael-tts` to pick up the new model.

---

### 8. `migrate-tier0-to-orin-nano.yml`

**Target:** `orin-nano`

**What it does:** Deploys Tier-0 sensory, voice, and core services to the Orin Nano. This is the foundational playbook that establishes the base service layer — the services that must be running before any higher-tier functionality (LLM inference, multimodal sidecars, etc.) can operate.

---

## Harness & Watchdog Architecture

Recent commits have significantly hardened the automation harness that orchestrates these playbooks:

- **4-Phase State Machine:** Every mutating operation now follows `PLAN → VALID

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 12:46 PM EST.*
