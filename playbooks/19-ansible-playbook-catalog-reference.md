# Ansible Playbook Catalog Reference

## Overview

This page documents the Ansible playbooks maintained in the `homelab-iac` repository. Each playbook automates the deployment, configuration, and lifecycle management of services across the homelab's nodes. Playbooks are the single source of truth for infrastructure state — running them from scratch should produce a fully operational environment.

The repository also includes **mutating tools** (e.g., `reset_sandbox`) gated behind a confirmation mechanism, and a **180-second background hang-watchdog** wired into task heartbeats and the ticket engine for resilience. Recent commits have hardened the watchdog with a 2-stage stall abort, added ticket deduplication with max-seq IDs, and introduced secret redaction across the harness.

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

**What it does:** Deploys a lightweight text-to-speech HTTP server powered by the Piper ONNX inference engine.

**Key actions:**

- Copies a Python server script to the target node
- Installs the Piper ONNX model and voice data
- Creates a systemd unit so the TTS service starts on boot
- Exposes an HTTP endpoint for synthesizing speech from text

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano`. This is the higher-fidelity voice model used for expressive speech output.

**Key actions:**

- Sets up a Python virtual environment under `/opt/gpt-sovits/venv`
- Installs model weights and dependencies
- Creates a `gpt-sovits-backend` systemd service
- Configures the `raphael-tts` service to interface with the backend

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes the GPT-SoVITS v2 model on custom voice clips collected for the homelab's personal voice profiles.

**Key actions:**

- Prepares training data directories
- Runs the fine-tuning pipeline on `orin-nano`
- Outputs updated model weights ready for deployment

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data harvested from various sources.

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin`, including speech-to-text, text-to-speech, and on-demand vision capabilities.

**Key variables and ports:**

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`
- **STT port:** `8001`
- **TTS port:** `8880`
- **Vision port:** `8082`

**Key actions:**

- Installs system audio and build dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, `python3-pip`, `curl`)
- Creates the directory structure under `/opt/raphael-multimodal` with subdirectories for `stt`, `tts`, and vision
- Sets ownership to `maynard:maynard` with mode `0755`
- Deploys the Qwen2.5-VL-7B vision model on-demand via llama-server

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated llama-server running a 32B parameter model on `agx-orin`. This is the primary LLM inference endpoint for the homelab.

---

### 7. `nightly-tts-train.yml`

**What it does:** Orchestrates autonomous nightly voice fine-tuning on `orin-nano`. This is a `oneshot` systemd service that runs as user `maynard`.

**Key actions:**

- **Sudoers rule:** Grants `maynard` passwordless access to start/stop/restart `gpt-sovits-backend` and `raphael-tts` systemd units (written to `/etc/sudoers.d/raphael-tts-train`, mode `0440`, validated with `visudo -cf`)
- **Systemd unit:** Installs `raphael-tts-nightly-train.service` at `/etc/systemd/system/` (mode `0644`)
  - Type: `oneshot`
  - User: `maynard`
  - Working directory: `{{ train_dir }}`
  - Sets `LD_LIBRARY_PATH` to the GPT-SoVITS venv
  - Runs `After=network.target`

This playbook is the automation backbone for continuous voice model improvement — every night, the system can retrain on fresh data without manual intervention.

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services to `orin-nano`. This is a migration playbook that consolidates critical always-on services onto the Orin Nano node.

---

## Harness & Watchdog Architecture

Recent commits have introduced significant hardening to the automation harness:

- **4-Phase State Machine:** The harness now uses a `PLAN → VALIDATE → EXECUTE → UPDATE_STATE` state machine, extracted as a clean refactor. This ensures every mutating action is planned and validated before execution.
- **2-Stage Stall Abort:** The 180-second hang-watchdog now has two abort stages — a soft warning and a hard kill — preventing runaway tasks from blocking the pipeline.
- **Ticket Deduplication & Max-Seq IDs:** The ticket engine now deduplicates alerts and uses monotonically increasing sequence IDs to prevent collisions.
- **Secret Redaction:** Sensitive values (API keys, tokens) are automatically redacted from logs and ticket output.
- **RAG Sync:** Commits now trigger incremental `sync_rag` including OtterWiki, with deleted document paths properly propagated and Qdrant re-synced on every commit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core capability — multiple playbooks deploy TTS engines (Piper, GPT-SoVITS) so Raphael can speak |
| **STT** | Speech-to-Text | Deployed as a sidecar on `agx-orin` (port 8001) for voice input processing |
| **LLM** | Large Language Model | The 32B model served via llama-server is the reasoning brain of the homelab |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Piper TTS for fast CPU

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 06:29 AM EST.*
