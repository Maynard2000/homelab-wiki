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

**What it does:** Deploys a Piper-based text-to-speech HTTP server on standard Ubuntu nodes. This is the lightweight TTS path — fast, low-latency, suitable for nodes that don't need the heavier GPT-SoVITS engine.

**How it works:** The playbook installs the Piper binary and model files, creates a systemd service unit, and exposes an HTTP endpoint for synthesis requests. It's the simplest TTS deployment in the catalog.

---

### 2. `deploy-gpt-sovits.yml`

**Target:** `orin-nano`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine — a higher-fidelity voice synthesis system that can clone and generate natural speech from reference audio. This is the primary voice engine for Raphael's expressive output.

**How it works:** Installs the GPT-SoVITS codebase and dependencies into `/opt/gpt-sovits/`, sets up a Python virtual environment, downloads model weights, and creates a systemd service (`gpt-sovits-backend`) that runs the inference server.

---

### 3. `finetune-gpt-sovits.yml`

**Target:** `orin-nano`

**What it does:** Fine-tunes GPT-SoVITS v2 on curated voice clips. This allows the TTS engine to learn new voices or improve pronunciation for specific phrases.

**How it works:** Prepares training data directories, invokes the GPT-SoVITS fine-tuning pipeline, and deploys the resulting model weights back to the inference server.

---

### 4. `deploy_raphael_harvester.yml`

**Target:** Worker node(s)

**What it does:** Creates dataset staging directories on worker nodes. This is the data-collection layer — it sets up the filesystem structure where harvested training data (audio clips, transcripts, etc.) is staged before being pulled into the fine-tuning pipeline.

---

### 5. `deploy-orin-multimodal.yml`

**Target:** `agx-orin`

**What it does:** Deploys the full multimodal sidecar stack — STT (speech-to-text), TTS (text-to-speech), and an on-demand vision model (Qwen2.5-VL-7B) — on the AGX Orin node.

**Key variables and ports:**

| Variable | Value | Purpose |
|---|---|---|
| `multimodal_root` | `/opt/raphael-multimodal` | Base directory |
| `stt_port` | `8001` | STT service endpoint |
| `tts_port` | `8880` | TTS service endpoint |
| `vision_port` | `8082` | Vision model endpoint |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` | LLM binary path |

**How it works:**

- Installs system audio and build dependencies (`ffmpeg`, `libsndfile1`, `python3-venv`, etc.)
- Creates the directory structure under `/opt/raphael-multimodal/` with subdirectories for `stt/`, `tts/`, and vision
- Sets up each sidecar as a separate service on its designated port
- The vision model (Qwen2.5-VL-7B) runs on-demand via `llama-server`

---

### 6. `deploy-orin-llm.yml`

**Target:** `agx-orin`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B-parameter model. This is the primary LLM inference endpoint on the AGX Orin.

**How it works:** Compiles `llama.cpp` with CUDA support, downloads the 32B model weights, and configures `llama-server` to serve the model via an OpenAI-compatible API.

---

### 7. `nightly-tts-train.yml`

**Target:** `orin-nano`

**What it does:** Sets up autonomous nightly voice fine-tuning. This is a scheduled job that automatically retrains the TTS model on new data without human intervention.

**How it works:**

- **Sudoers rule:** Grants user `maynard` passwordless `systemctl` access to start/stop/restart `gpt-sovits-backend` and `raphael-tts` services. Installed at `/etc/sudoers.d/raphael-tts-train` with mode `0440` and validated via `visudo -cf`.
- **Systemd service:** Installs `raphael-tts-nightly-train.service` as a `Type=oneshot` unit running as user `maynard` from the training directory, with `LD_LIBRARY_PATH` pointing into the GPT-SoVITS virtual environment.
- The service is triggered on a nightly schedule (via a timer unit or external cron) to run the fine-tuning pipeline.

---

### 8. `migrate-tier0-to-orin-nano.yml`

**Target:** `orin-nano`

**What it does:** Deploys Tier-0 sensory, voice, and core services to the Orin Nano. "Tier-0" refers to the most critical, always-on services that form the base layer of Raphael's capabilities — sensory input processing, voice synthesis, and core runtime services.

---

## Harness & Watchdog Architecture

Recent commits have significantly hardened the automation harness:

- **4-Phase State Machine:** Every mutating operation now follows `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`. This prevents partial or inconsistent state changes by requiring validation before execution.
- **2-Stage Stall Abort:** The 180-second hang-watchdog now has two abort stages — a soft warning and a hard kill — preventing runaway tasks from blocking the pipeline indefinitely.
- **Ticket Deduplication & Max-Seq IDs:** The ticket engine now deduplicates alerts and uses monotonically increasing sequence IDs to prevent duplicate or out-of-order ticket processing.
- **Secret Redaction:** Sensitive values (API keys

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 04:32 PM EST.*
