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
- Target: Ubuntu nodes (not Orin-class hardware)
- Engine: Piper (fast, CPU-friendly neural TTS)
- Output: HTTP endpoint serving synthesized speech

---

### 2. `deploy-gpt-sovits.yml`

**What it does:** Deploys the GPT-SoVITS v2/v3 TTS engine on `orin-nano`. This is the high-quality, voice-cloning TTS path used for Raphael's primary voice output.

**Key details:**
- Target: `orin-nano`
- Engine: GPT-SoVITS v2/v3
- Provides richer, more natural speech than Piper

---

### 3. `finetune-gpt-sovits.yml`

**What it does:** Fine-tunes GPT-SoVITS v2 on specific voice clips. This allows customizing the voice character by training on reference audio samples.

**Key details:**
- Target: `orin-nano`
- Input: Voice clip dataset
- Output: Fine-tuned model weights

---

### 4. `deploy_raphael_harvester.yml`

**What it does:** Creates dataset staging directories on worker nodes. This prepares the filesystem layout for data collection pipelines (audio captures, training corpora, etc.).

**Key details:**
- Target: Worker node(s)
- Creates directory structures for dataset staging

---

### 5. `deploy-orin-multimodal.yml`

**What it does:** Deploys the full multimodal sidecar stack on `agx-orin`, including Speech-to-Text (STT), Text-to-Speech (TTS), and an on-demand vision model (Qwen2.5-VL-7B).

**Key details:**
- Target: `agx-orin`
- Root directory: `/opt/raphael-multimodal`
- Models directory: `/opt/models`
- LLM binary: `/opt/llama.cpp/build/bin/llama-server`
- **STT port:** `8001`
- **TTS port:** `8880`
- **Vision port:** `8082`
- Installs system dependencies: `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`
- Creates structured directories under `multimodal_root` (owned by `maynard`)

---

### 6. `deploy-orin-llm.yml`

**What it does:** Builds and deploys a CUDA-accelerated `llama-server` on `agx-orin` for running 32B-parameter language models locally.

**Key details:**
- Target: `agx-orin`
- Builds llama.cpp with CUDA support
- Serves 32B models via OpenAI-compatible API

---

### 7. `nightly-tts-train.yml`

**What it does:** Sets up an autonomous nightly voice fine-tuning pipeline on `orin-nano`. This is a `oneshot` systemd service that runs after network is available, training the TTS model on fresh data.

**Key details:**
- Target: `orin-nano`
- Installs a sudoers rule at `/etc/sudoers.d/raphael-tts-train` (mode `0440`, validated with `visudo -cf`)
- Grants user `maynard` passwordless control over:
  - `gpt-sovits-backend` (start/stop/restart)
  - `raphael-tts` (start/stop/restart)
- Creates systemd unit: `/etc/systemd/system/raphael-tts-nightly-train.service`
  - Type: `oneshot`
  - User: `maynard`
  - Working directory: `{{ train_dir }}`
  - Sets `LD_LIBRARY_PATH` for the GPT-SoVITS venv

---

### 8. `migrate-tier0-to-orin-nano.yml`

**What it does:** Deploys Tier-0 sensory, voice, and core services to `orin-nano`. This is the foundational playbook that establishes the critical-path services (perception, speech, and core runtime) on the Orin Nano edge node.

**Key details:**
- Target: `orin-nano`
- Tier-0 = highest priority services that must be running for the assistant to function

---

## Harness & Watchdog Architecture

Recent commits have significantly hardened the automation harness:

- **4-Phase State Machine:** Every mutating operation now follows `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, extracted from the monolithic harness into a clean state machine (`3b90bcc`).
- **2-Stage Stall Abort:** The 180-second hang-watchdog now has two abort stages — a soft warning and a hard kill — preventing runaway tasks from blocking the pipeline (`dac8ccd`).
- **Ticket Deduplication & Max-Seq IDs:** The ticket engine deduplicates alerts and assigns monotonically increasing sequence IDs to prevent confusion (`dac8ccd`).
- **Secret Redaction:** Sensitive values (API keys, tokens) are automatically redacted from logs and ticket bodies (`dac8ccd`).
- **Tool Safety Invariant:** The prompt's tool safety rules are synced with `harness_policy.MUTATING_TOOLS` to ensure the LLM never invokes destructive operations without confirmation (`f29edaa`).

---

## RAG Sync Integration

Recent commits also wired the playbook repository into the RAG (Retrieval-Augmented Generation) pipeline:

- `sync_rag` now includes OtterWiki and sends deleted document paths during incremental syncs (`dfe0085`, `aafa184`).
- Qdrant vector store is synced on every commit to keep embeddings fresh (`aafa184`).
- `rag_search` stays inline when verified lessons match, avoiding redundant

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 05:47 PM EST.*
