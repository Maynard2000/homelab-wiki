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

**What it does:** Deploys a Piper-based text-to-speech HTTP server on standard Ubuntu nodes. This is the lightweight TTS option for nodes that don't need the heavier GPT-SoVITS engine.

**Key details:**
- Runs as a systemd service
- Exposes an HTTP endpoint for TTS synthesis requests
- Designed for Ubuntu-based general-purpose nodes

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano`. This is the high-quality, voice-cloning-capable TTS system used for Raphael's primary voice output.

**Key details:**
- Targets `orin-nano` specifically (NVIDIA Jetson hardware)
- Installs the GPT-SoVITS backend as a systemd service (`gpt-sovits-backend`)
- Also manages the `raphael-tts` service that fronts the engine

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes the GPT-SoVITS v2 model on custom voice clips. This allows Raphael to develop a unique voice identity or adapt to new reference audio.

**Key details:**
- Runs on `orin-nano`
- Consumes voice clip datasets
- Produces updated model weights for the TTS engine

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data harvested across the homelab.

**Key details:**
- Targets worker node(s)
- Sets up directory structure for data staging
- Supports the data pipeline feeding fine-tuning playbooks

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin`, including Speech-to-Text (STT), Text-to-Speech (TTS), and an on-demand vision model (Qwen2.5-VL-7B).

**Key details:**
- **Target:** `agx-orin`
- **Root directory:** `/opt/raphael-multimodal`
- **Models directory:** `/opt/models`
- **Ports:**
  - STT: `8001`
  - TTS: `8880`
  - Vision (on-demand): `8082`
- **LLM binary:** `/opt/llama.cpp/build/bin/llama-server`
- Installs system dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Creates structured subdirectories under `multimodal_root` for each sidecar
- Runs as user `maynard` with `become: true` (privilege escalation)

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on `agx-orin`. This is the primary local LLM inference endpoint.

**Key details:**
- Compiles llama.cpp with CUDA support
- Deploys the server binary for 32B-class models
- Serves as the reasoning backbone for Raphael

---

### 7. `nightly-tts-train.yml`

**What it does:** Runs an autonomous nightly voice fine-tuning job on `orin-nano`. This is the "Autonomous Voice & Delivery Optimizer" — it continuously improves TTS quality without manual intervention.

**Key details:**
- **Systemd service:** `raphael-tts-nightly-train.service`
- **Type:** `oneshot` (runs to completion, not a daemon)
- **User:** `maynard`
- **Working directory:** `{{ train_dir }}`
- **Environment:** Sets `LD_LIBRARY_PATH` for GPT-SoVITS venv
- **Sudoers rule:** Grants `maynard` passwordless access to start/stop/restart both `gpt-sovits-backend` and `raphael-tts` services
- **Sudoers file:** `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`)

The sudoers configuration:
```
maynard ALL=(ALL) NOPASSWD: /bin/systemctl start gpt-sovits-backend,
  /bin/systemctl stop gpt-sovits-backend,
  /bin/systemctl restart gpt-sovits-backend,
  /bin/systemctl start raphael-tts,
  /bin/systemctl stop raphael-tts,
  /bin/systemctl restart raphael-tts
```

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services to `orin-nano`. This is the foundational playbook that establishes the critical-path services — the ones Raphael cannot function without.

**Key details:**
- Targets `orin-nano`
- Covers Tier-0 (highest priority) service classification
- Includes sensory input, voice output, and core runtime services

---

## Harness & Watchdog Architecture

Recent commits have introduced significant hardening to the automation harness:

- **4-Phase State Machine:** Every mutating operation follows `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`. This prevents partial or unsafe changes.
- **2-Stage Stall Abort:** The 180-second hang-watchdog now has two escalation stages before killing a stuck task.
- **Ticket Deduplication:** The ticket engine uses max-sequence IDs to prevent duplicate alerts.
- **Secret Redaction:** Sensitive values are automatically redacted from logs and ticket output.
- **Tool Safety Invariant:** Mutating tools are synchronized with `harness_policy.MUTATING_TOOLS` to ensure consistent gating.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 01:26 AM EST.*
