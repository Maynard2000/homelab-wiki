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
| `deploy-orin-llm.yml` | AGX Orin | Builds and deploys CUDA llama-server (32B) |
| `nightly-tts-train.yml` | `orin-nano` | Autonomous nightly voice fine-tuning |
| `migrate-tier0-to-orin-nano.yml` | `orin-nano` | Deploys Tier-0 sensory, voice, and core services |

---

## Playbook Details

### 1. `deploy_raphael_tts_ubuntu.yml`

**What it does:** Deploys a lightweight text-to-speech HTTP server powered by the Piper ONNX inference engine.

**Key actions:**

- Copies a Python server script (`server.py`) into `/opt/piper/` with executable permissions (`0755`), owned by the configured `raphael_user`.
- The server uses `onnxruntime` and `numpy` to run inference against a pre-trained voice model:
  - **Model:** `/opt/piper/voices/en_US-amy-medium.onnx`
  - **Config:** `/opt/piper/voices/en_US-amy-medium.onnx.json`
- Installs and enables a systemd service for the TTS server.

---

### 2. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on the AGX Orin — Speech-to-Text, Text-to-Speech, and an on-demand vision-language model.

**Key variables and ports:**

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`
- **STT port:** `8001`
- **TTS port:** `8880`
- **Vision port:** `8082`

**Key actions:**

- Installs system audio and build dependencies via `apt`: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.
- Creates a structured directory layout under `/opt/raphael-multimodal/` with subdirectories for `stt`, `tts`, and vision components, owned by `maynard`.
- Deploys the vision sidecar using Qwen2.5-VL-7B on demand via the llama-server binary.

---

### 3. `nightly-tts-train.yml`

**What it does:** Sets up an autonomous nightly voice and delivery optimization pipeline on the Orin Nano. This is the self-improvement loop — the system retrains its own TTS voice overnight.

**Key actions:**

- **Sudoers configuration:** Writes a restricted sudoers file at `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`). The user `maynard` is granted passwordless `systemctl` access to exactly two services:
  - `gpt-sovits-backend` (start/stop/restart)
  - `raphael-tts` (start/stop/restart)
- **Systemd service:** Installs `raphael-tts-nightly-train.service` at `/etc/systemd/system/` (mode `0644`):
  - **Type:** `oneshot` (runs once per trigger, not a daemon)
  - **User:** `maynard`
  - **Working directory:** `{{ train_dir }}`
  - **Environment:** Sets `LD_LIBRARY_PATH` to the GPT-SoVITS virtual environment
  - **Description:** "Autonomous Voice & Delivery Optimizer (Orin Nano)"
  - **Dependency:** Starts after `network.target`

---

### 4. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services to the Orin Nano. This playbook handles the migration of foundational capabilities to the edge device, ensuring the Orin Nano can operate as a self-sufficient node for real-time interaction.

---

### 5. `deploy-gpt-sovits.yml` & `finetune-gpt-sovits.yml`

**What they do:** These two playbooks work as a pair on `orin-nano`:

- **`deploy-gpt-sovits.yml`** installs the GPT-SoVITS v2/v3 TTS engine — a higher-fidelity voice cloning and synthesis system compared to Piper.
- **`finetune-gpt-sovits.yml`** fine-tunes the GPT-SoVITS v2 model on custom voice clips, enabling personalized voice output. The nightly training playbook (`nightly-tts-train.yml`) automates this process on a schedule.

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` on the AGX Orin, serving a 32B-parameter large language model. This is the primary LLM inference endpoint for the homelab's AI capabilities.

---

### 7. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. This supports the data collection pipeline — harvested data is staged here before being processed into training datasets.

---

## How It All Wires Together

The playbooks form a layered deployment architecture:

- **Tier-0 (Edge):** `migrate-tier0-to-orin-nano.yml` establishes core sensory and voice capabilities on the Orin Nano.
- **Multimodal (AGX Orin):** `deploy-orin-multimodal.yml` adds STT (`:8001`), TTS (`:8880`), and vision (`:8082`) sidecars.
- **LLM Inference (AGX Orin):** `deploy-orin-llm.yml` provides the 32B model via `llama-server`.
- **Voice Training Loop (Orin Nano):** `nightly-tts-train.yml` + `finetune-gpt-sovits.yml` create a self-improving TTS pipeline.
- **Lightweight TTS (Ubuntu):** `deploy_raphael_tts_ubuntu.yml` provides a fast Piper-based fallback.
- **Data Pipeline:** `deploy_raphael_harvester.yml` stages data for training.

All playbooks use `become: true` for privilege escalation, target specific hosts by inventory group, and deploy systemd units for process management. The harness's 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) governs how these playbooks are orchestrated and monitored.

---

## Learning Corner: Acronyms (TLAs

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:44 AM EST.*
