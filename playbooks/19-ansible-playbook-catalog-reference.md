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

**How it works:** The playbook installs the Piper runtime, copies voice model files, and configures a systemd service that exposes an HTTP endpoint for speech synthesis requests.

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano`. This is the high-quality voice cloning and synthesis engine used for Raphael's primary voice output.

**How it works:** Sets up a Python virtual environment under `/opt/gpt-sovits/venv`, installs dependencies, copies model weights, and registers a `gpt-sovits-backend` systemd service.

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes GPT-SoVITS v2 on custom voice clips recorded or collected for Raphael's voice profile. This is a manual or semi-automated process.

**How it works:** Runs the GPT-SoVITS fine-tuning pipeline against a dataset of voice samples, producing updated model weights that can be swapped into the inference backend.

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. These directories serve as collection points for training data (voice clips, text corpora, etc.) before being aggregated for fine-tuning runs.

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin` — Speech-to-Text (STT), Text-to-Speech (TTS), and an on-demand vision model (Qwen2.5-VL-7B).

**Key configuration variables:**

- `multimodal_root`: `/opt/raphael-multimodal`
- `models_dir`: `/opt/models`
- `llama_bin`: `/opt/llama.cpp/build/bin/llama-server`
- **STT port:** `8001`
- **TTS port:** `8880`
- **Vision port:** `8082`

**How it works:** The playbook installs system audio and build dependencies (`python3-venv`, `ffmpeg`, `libsndfile1`, `curl`), creates the directory structure under `/opt/raphael-multimodal/` with subdirectories for `stt`, `tts`, and vision, then deploys each sidecar as a separate service. The vision model runs on-demand via `llama-server` to conserve GPU memory.

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on `agx-orin`. This is the primary local LLM inference endpoint.

**How it works:** Compiles `llama.cpp` with CUDA support, downloads or copies model weights, and configures the server binary at `/opt/llama.cpp/build/bin/llama-server` with appropriate context length and GPU offload settings.

---

### 7. `nightly-tts-train.yml`

**What it does:** Runs an autonomous nightly voice fine-tuning job on `orin-nano`. This is the self-improvement loop — Raphael's voice gets better over time without manual intervention.

**How it works:**

- Installs a sudoers rule at `/etc/sudoers.d/raphael-tts-train` granting the `maynard` user passwordless `systemctl` access to `gpt-sovits-backend` and `raphael-tts` services (start/stop/restart only).
- Registers a `Type=oneshot` systemd service (`raphael-tts-nightly-train.service`) that runs as user `maynard` from the configured `train_dir`.
- Sets `LD_LIBRARY_PATH` to the GPT-SoVITS venv library path so the training process can find native dependencies.
- Triggered nightly via a systemd timer; the oneshot service runs the fine-tuning pipeline, then restarts the TTS backend to pick up new weights.

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services onto `orin-nano`. "Tier-0" refers to the most critical, always-on capabilities — the services that must be running for Raphael to perceive and interact with the world.

**How it works:** This is a migration playbook that consolidates essential services onto the Orin Nano, ensuring the node can function as a standalone Raphael instance even if other nodes are unavailable.

---

## Harness & Watchdog Architecture

Recent commits have significantly hardened the automation harness that orchestrates these playbooks:

- **4-Phase State Machine:** Every mutating operation now follows `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`. This prevents partial or inconsistent state changes.
- **2-Stage Stall Abort:** The 180-second hang-watchdog now has two abort stages — a soft warning and a hard kill — preventing runaway tasks from blocking the pipeline.
- **Ticket Deduplication & Max-Seq IDs:** The ticket engine deduplicates alerts and uses monotonically increasing sequence IDs to prevent collisions.
- **Secret Redaction:** Sensitive values (API keys, tokens) are automatically redacted from logs and ticket bodies.
- **RAG Sync:** Commits now trigger incremental `sync_rag` runs that include deleted document paths and sync OtterWiki content to Qdrant, keeping the knowledge base current.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core capability — converts Raphael's text output into spoken voice

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 02:01 PM EST.*
