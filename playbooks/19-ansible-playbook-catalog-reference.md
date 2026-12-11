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

**What it does:** Deploys a lightweight text-to-speech HTTP server powered by the Piper ONNX inference engine.

**Key actions:**

- Copies a Python server script to the target node
- Installs the Piper ONNX model and voice data
- Creates a systemd unit for automatic startup
- Exposes an HTTP endpoint for TTS synthesis requests

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 high-fidelity TTS engine on `orin-nano`.

**Key actions:**

- Clones or pulls the GPT-SoVITS repository
- Sets up a Python virtual environment with CUDA dependencies
- Installs reference voice models
- Creates a systemd service (`gpt-sovits-backend`) for the inference server

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes GPT-SoVITS v2 on custom voice clips to produce a personalized voice model.

**Key actions:**

- Prepares training data directories
- Runs the GPT-SoVITS fine-tuning pipeline
- Exports the resulting model weights for use by the inference server

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes for data collection and harvesting pipelines.

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin`, including STT, TTS, and on-demand vision inference.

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
- Deploys each sidecar as a separate service on its designated port

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` running a 32B parameter model on `agx-orin`.

**Key actions:**

- Compiles `llama.cpp` with CUDA support
- Deploys the `llama-server` binary to `/opt/llama.cpp/build/bin/`
- Configures the server to serve the 32B model with appropriate context length and GPU offload settings

---

### 7. `nightly-tts-train.yml`

**What it does:** Runs an autonomous nightly voice fine-tuning job on `orin-nano`, functioning as a self-improving voice pipeline.

**Key actions:**

- **Sudoers rule:** Grants user `maynard` passwordless `systemctl` access to `gpt-sovits-backend` and `raphael-tts` services (start/stop/restart only). Written to `/etc/sudoers.d/raphael-tts-train` with mode `0440` and validated via `visudo -cf`.
- **Systemd service:** Installs `raphael-tts-nightly-train.service` as a `Type=oneshot` unit running as user `maynard` in the training directory, with `LD_LIBRARY_PATH` pointed at the GPT-SoVITS venv.
- **Trigger:** Designed to run on a nightly schedule (via systemd timer or cron), automatically fine-tuning the voice model and restarting the TTS backend to pick up improvements.

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services to `orin-nano`, consolidating critical infrastructure onto a single edge node.

---

## Harness & Watchdog Architecture

Recent commits have introduced significant hardening to the automation harness:

- **4-Phase State Machine:** Every mutating operation now follows `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, extracted as a dedicated refactor. This prevents partial or unvalidated mutations from reaching production.
- **2-Stage Stall Abort:** The 180-second hang-watchdog now has two abort stages — a soft warning and a hard kill — improving resilience against hung tasks.
- **Ticket Deduplication & Max-Seq IDs:** The ticket engine deduplicates alerts and assigns monotonically increasing sequence IDs to prevent ticket storms.
- **Secret Redaction:** Sensitive values (API keys, tokens) are automatically redacted from logs and ticket payloads.
- **Tool Safety Invariant:** The `TOOL SAFETY INVARIANT` prompt is synced with `harness_policy.MUTATING_TOOLS`, ensuring the LLM harness never executes destructive operations without explicit confirmation.

---

## RAG Sync Integration

Recent commits also wired the playbook repository into the RAG (Retrieval-Augmented Generation) sync pipeline:

- `sync_rag` now includes OtterWiki content and sends deleted document paths during incremental syncs
- Qdrant vector store is synchronized on every commit
- `rag_search` is kept inline when verified lessons match, reducing latency

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **TTS** | Text-to-Speech | Core capability — Piper and GPT-SoVITS give Raphael voice output |
| **STT** | Speech-to-Text | Inbound voice input via the multimodal sidecar on

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:13 AM EST.*
