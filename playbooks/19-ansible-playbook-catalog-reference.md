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

**What it does:** Deploys a Piper-based text-to-speech HTTP server on standard Ubuntu nodes. This is the lightweight TTS path — fast, low-latency, suitable for short utterances and system notifications.

**Key details:**
- Runs as a systemd service on Ubuntu hosts
- Exposes an HTTP endpoint for TTS synthesis requests
- Designed for nodes that don't need the heavier GPT-SoVITS pipeline

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano`. This is the high-quality, voice-cloning TTS path used for Raphael's primary voice output.

**Key details:**
- Targets `orin-nano` specifically (ARM64 + CUDA capable)
- Installs the GPT-SoVITS inference backend as a systemd service (`gpt-sovits-backend`)
- The `raphael-tts` service wraps the backend for the homelab's API layer

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes a GPT-SoVITS v2 model on custom voice clips. This allows Raphael to develop a consistent, personalized voice over time.

**Key details:**
- Runs on `orin-nano` where GPU training is feasible
- Consumes voice clip datasets staged by the harvester playbook
- Produces updated model weights that the inference backend loads on restart

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data (voice clips, conversation logs, etc.) before being consumed by fine-tuning playbooks.

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin` — Speech-to-Text (STT), Text-to-Speech (TTS), and an on-demand vision model (Qwen2.5-VL-7B).

**Key details:**
- **Root directory:** `/opt/raphael-multimodal`
- **Models directory:** `/opt/models`
- **llama-server binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Service ports:**
  - STT: port `8001`
  - TTS: port `8880`
  - Vision (Qwen2.5-VL-7B): port `8082`
- Installs system dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Creates structured directories under `multimodal_root` for each sidecar (stt, tts, vision)
- Runs with `become: true` (root privileges) and files owned by `maynard`

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on `agx-orin`. This is the primary local LLM inference endpoint.

**Key details:**
- Compiles llama.cpp with CUDA support for the Orin GPU
- Serves an OpenAI-compatible API for chat completions
- 32B model balances capability vs. memory constraints on embedded hardware

---

### 7. `nightly-tts-train.yml`

**What it does:** Runs an autonomous nightly voice fine-tuning job on `orin-nano`. This is the "Autonomous Voice & Delivery Optimizer" — it periodically retrains the TTS model to improve quality and consistency.

**Key details:**
- Installs a sudoers rule at `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`)
- Grants user `maynard` passwordless sudo for specific systemctl commands:
  - `start/stop/restart gpt-sovits-backend`
  - `start/stop/restart raphael-tts`
- Creates systemd service at `/etc/systemd/system/raphael-tts-nightly-train.service`
- Service type: `oneshot` (runs to completion, not a daemon)
- Runs as user `maynard` from the training directory (`{{ train_dir }}`)
- Sets `LD_LIBRARY_PATH` to `/opt/gpt-sovits/venv/lib/` for proper library resolution
- Triggers after `network.target`

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services to `orin-nano`. This is the foundational playbook that establishes the base runtime environment — everything else layers on top.

**Key details:**
- Targets `orin-nano` as the primary edge AI node
- Establishes the directory structure and service units that other playbooks depend on
- "Tier-0" designation means these services must be running before higher-tier services can function

---

## Harness & Resilience Architecture

The homelab's automation harness (not an Ansible playbook itself, but the system that orchestrates them) includes:

- **4-Phase State Machine:** Every mutating operation flows through `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`. This prevents partial or unvalidated changes from reaching production.
- **180-Second Hang Watchdog:** Monitors task heartbeats. If a task stalls beyond 180 seconds, the watchdog triggers a 2-stage stall abort (first a soft warning, then a hard kill).
- **Ticket Engine:** Generates tickets for failures with deduplication (no duplicate tickets for the same issue) and max-seq IDs (monotonically increasing identifiers).
- **Secret Redaction:** Sensitive values (API keys, tokens) are automatically redacted from logs and ticket bodies.
- **RAG Sync:** Recent commits added `sync_rag` integration with

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 09:40 PM EST.*
