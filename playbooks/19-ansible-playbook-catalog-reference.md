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

**What it does:** Deploys a Piper-based text-to-speech HTTP server on standard Ubuntu nodes. This is the lightweight TTS option for machines that don't need the heavier GPT-SoVITS engine.

**Key details:**
- Installs and configures a systemd service exposing a TTS HTTP endpoint
- Designed for Ubuntu-based hosts (not the Orin edge devices)

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano`. GPT-SoVITS is a higher-quality, voice-cloning-capable TTS system that produces more natural speech than Piper.

**Key details:**
- Targets `orin-nano` specifically (ARM64 + CUDA)
- Sets up the Python virtual environment and model weights
- Creates a systemd unit (`gpt-sovits-backend`) for lifecycle management

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes GPT-SoVITS v2 on custom voice clips. This allows Raphael to develop a unique, personalized voice rather than using a generic model.

**Key details:**
- Runs on `orin-nano` where GPU training is feasible
- Consumes voice clip datasets and produces updated model weights
- Can be triggered manually or via the nightly automation playbook

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data (voice clips, documents, images) that will later be harvested and used for fine-tuning or RAG ingestion.

**Key details:**
- Targets worker node(s) across the fleet
- Sets up directory structure with appropriate permissions
- Lightweight — no model deployment, just filesystem scaffolding

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin`, including speech-to-text (STT), text-to-speech (TTS), and an on-demand vision model (Qwen2.5-VL-7B).

**Key details:**
- **Target:** `agx-orin`
- **Root directory:** `/opt/raphael-multimodal`
- **Models directory:** `/opt/models`
- **llama-server binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Service ports:**
  - STT: `8001`
  - TTS: `8880`
  - Vision (Qwen2.5-VL-7B): `8082`
- Installs system dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Creates directory structure under `multimodal_root` with subdirectories for `stt`, `tts`, and vision
- Runs as user `maynard` with `become: true` for privileged operations

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated llama-server running a 32B parameter model on `agx-orin`. This is the primary LLM inference endpoint for the homelab.

**Key details:**
- Compiles llama.cpp with CUDA support for the Orin's GPU
- Serves a 32B model (likely Qwen2.5 or similar) via an OpenAI-compatible API
- Shares the `/opt/llama.cpp/build/bin/llama-server` binary with the multimodal playbook

---

### 7. `nightly-tts-train.yml`

**What it does:** Orchestrates autonomous nightly voice fine-tuning on `orin-nano`. This is the automation layer that ensures Raphael's voice continuously improves without manual intervention.

**Key details:**
- **Systemd service:** `raphael-tts-nightly-train.service`
  - Type: `oneshot` (runs to completion, not a daemon)
  - User: `maynard`
  - Runs after `network.target`
  - Working directory: `{{ train_dir }}`
  - Sets `LD_LIBRARY_PATH` for the GPT-SoVITS venv
- **Sudoers configuration:** `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`)
  - Grants user `maynard` passwordless sudo for:
    - `systemctl start/stop/restart gpt-sovits-backend`
    - `systemctl start/stop/restart raphael-tts`
- This allows the nightly training job to stop the live TTS service, swap in newly trained weights, and restart — all without human intervention

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 (critical priority) sensory, voice, and core services to `orin-nano`. This playbook represents the foundational layer of Raphael's perception and expression capabilities.

**Key details:**
- Targets `orin-nano`
- Covers the essential services that must be running for the homelab to function
- "Tier-0" designation means these are deployed first and have the highest recovery priority

---

## Harness & Watchdog Architecture

Recent commits have significantly hardened the automation harness:

- **4-Phase State Machine:** Every mutating operation now follows `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`. This prevents partial or inconsistent state changes.
- **2-Stage Stall Abort:** The 180-second hang-watchdog now has two escalation stages — a soft warning followed by a hard abort — preventing infinite hangs.
- **Ticket Deduplication & Max-Seq IDs:** The ticket engine now deduplicates alerts and uses monotonically increasing sequence IDs to prevent collisions.
- **Secret Redaction:** Sensitive values (API keys, tokens) are automatically redacted from logs and ticket output.
-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:16 AM EST.*
