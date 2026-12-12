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

**What it does:** Deploys a Piper-based text-to-speech HTTP server on standard Ubuntu nodes. This is the lightweight TTS path for nodes that don't need the heavier GPT-SoVITS engine.

**Key details:**
- Targets general Ubuntu hosts
- Produces a systemd-managed HTTP service for TTS inference

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano`. This is the high-quality, voice-cloning TTS backend used for Raphael's primary voice output.

**Key details:**
- Target: `orin-nano`
- Installs the GPT-SoVITS engine and its Python virtual environment
- Creates a systemd unit (`gpt-sovits-backend`) for the inference server

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes a GPT-SoVITS v2 model on custom voice clips. This allows Raphael to adopt or refine a specific voice persona.

**Key details:**
- Target: `orin-nano`
- Runs training against the GPT-SoVITS v2 architecture
- Produces updated model weights that the backend can load

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data (voice clips, text corpora, etc.) gathered across the homelab.

**Key details:**
- Targets worker node(s)
- Sets up directory structure and permissions for data staging

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin`, including STT (speech-to-text), TTS (text-to-speech), and an on-demand vision model (Qwen2.5-VL-7B).

**Key details:**
- Target: `agx-orin`
- Root directory: `/opt/raphael-multimodal`
- Models directory: `/opt/models`
- Uses `llama-server` binary at `/opt/llama.cpp/build/bin/llama-server`
- Installs system dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Creates subdirectories under `multimodal_root` for `stt`, `tts`, and vision

**Service ports:**

| Service | Port |
|---|---|
| STT (speech-to-text) | `8001` |
| TTS (text-to-speech) | `8880` |
| Vision (Qwen2.5-VL-7B) | `8082` |

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on `agx-orin`. This is the primary LLM inference endpoint for the homelab.

**Key details:**
- Target: `agx-orin`
- Compiles llama.cpp with CUDA support
- Serves a 32B model via the `llama-server` binary

---

### 7. `nightly-tts-train.yml`

**What it does:** Runs an autonomous nightly voice fine-tuning job on `orin-nano`. This is the "Autonomous Voice & Delivery Optimizer" — it periodically retrains the TTS model to improve quality and delivery.

**Key details:**
- Target: `orin-nano`
- Installs a sudoers rule at `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`)
- Grants user `maynard` passwordless sudo for `gpt-sovits-backend` and `raphael-tts` systemctl start/stop/restart
- Creates systemd oneshot service: `raphael-tts-nightly-train.service`
  - Runs as user `maynard`
  - Working directory: `{{ train_dir }}`
  - Sets `LD_LIBRARY_PATH` to `/opt/gpt-sovits/venv/lib/`
  - Triggers after `network.target`

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services to `orin-nano`. This playbook consolidates the foundational services that make the Orin Nano a first-class Raphael node.

**Key details:**
- Target: `orin-nano`
- Deploys sensory processing, voice pipeline, and core infrastructure services
- Represents the "Tier-0" baseline — the minimum viable service set for a primary node

---

## Harness & Safety Architecture

Recent commits have introduced significant hardening to the automation harness:

- **4-Phase State Machine:** Every mutating operation now follows `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, ensuring no action runs without validation.
- **2-Stage Stall Abort:** The 180-second hang-watchdog can now escalate — first warning, then abort — preventing silent hangs from blocking the pipeline.
- **Ticket Deduplication & Max-Seq IDs:** The ticket engine deduplicates alerts and assigns monotonically increasing sequence IDs for reliable ordering.
- **Secret Redaction:** Sensitive values (API keys, tokens) are automatically redacted from logs and ticket output.
- **Tool Safety Invariant:** Mutating tools are synced with `harness_policy.MUTATING_TOOLS` to ensure the confirmation gate covers all dangerous operations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core capability — converts Raphael's text output into spoken audio via Piper or GPT

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:01 AM EST.*
