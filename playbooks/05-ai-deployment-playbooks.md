# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks in `~/homelab-iac`. Each node runs specialized inference workloads—LLM serving, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture follows a **right-sized inference** philosophy: everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). All inference runs 100% locally on the LAN and over Tailscale HTTPS.

---

## 1. What Is Installed & Configured

| Node (Hostname & IP) | Playbook(s) | Services Deployed |
|---|---|---|
| `ai-master` | `ai-master.yml` | Raphael Runner (FastAPI) |
| `z170n` | `z170n.yml` | llama-server (Qwen2.5-Coder-14B) |
| `agx-orin` | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B-A3B), Kokoro TTS |
| `orin-nano` | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine |

---

## 2. What Each Service Does

### Raphael Runner (`ai-master`)

The central web interface and AI gateway. A FastAPI app served by uvicorn on `127.0.0.1:8090` that handles routing, tool registries, and state management—never heavy model weights or vector databases. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on `z170n` (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on discrete VRAM, providing fast, high-token-rate responses for everyday code generation, ops tasks, and tool-loop calls. This is the **Tier-1 Fast Tactician**—the go-to model for routine work.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. Key configuration details from the playbook:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF quantized, split across 2 shards)
- **Port:** `8080` bound to `0.0.0.0`
- **Context:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache to save VRAM)
- **Flash attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction with 2 draft tokens)
- **Lazy loading:** `--lazy-mode on` with `--load-mode mmap` for memory-mapped model loading
- **Systemd unit:** `/etc/systemd/system/llama-server.service`, runs as `maynard`, restarts on failure after 5 seconds

### Kokoro TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight 82M-parameter text-to-speech sidecar using ONNX runtime. It runs a FastAPI server on port `8880` with the **Great Sage DSP** post-processing pipeline—mathematically fitted parameters for pitch lift (1.08×), pre-emphasis, multi-tap reverb, and stereo widening. Model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are downloaded from GitHub releases and stored in `/opt/raphael-multimodal/tts/kokoro/`.

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`, this is a higher-fidelity TTS engine cloned from the RVC-Boss repository. It runs in a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0) specifically built for aarch64. The playbook installs system audio libraries (ffmpeg, sox, libsox), CUDA/cuDNN runtime packages, and force-locks specific NVIDIA library versions (cuDSS, cuSPARSELt) to prevent dependency drift.

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via Ansible playbooks in `~/homelab-iac`. The controller (`ai-master`) pushes configurations to target nodes using inventory variables resolved from `inventory.json` and `profile_infra.yaml`. Each playbook is idempotent—safe to re-run—and uses systemd handlers to restart services only when configuration files change.

### Data Flow & Routing

- **Raphael Runner** (`ai-master:8090`) receives user requests and routes them to the appropriate inference backend based on task complexity.
- **Tier-1 queries** (fast code, ops) → `z170n` llama-server (Qwen2.5-Coder-14B)
- **Tier-2 queries** (deep reasoning, multi-file surgery) → `agx-orin` llama-server (Qwen4-35B-A3B, port 8080)
- **TTS requests** → `agx-orin` Kokoro (port 8880) or `orin-nano` GPT-SoVITS depending on fidelity requirements
- **RAG search** → Qdrant vector database on `orin-nano` (Sensory & RAG Hub), synced via `sync_rag` on every commit

### Recent Infrastructure Changes

From recent commits:
- **Harness state machine:** Refactored to a 4-phase model (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for safer tool execution
- **RAG sync:** Now includes OtterWiki and sends deleted document paths during incremental sync
- **Watchdog hardening:** 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction added
- **Tool safety:** `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All services are defined in Ansible playbooks, not manually configured—enables reproducibility and version control |
| **LLM** | Large Language Model | The core AI capability; multiple models serve different speed/depth tradeoffs |
| **TTS** | Text-to-Speech | Two engines (Kokoro, GPT-SoVITS) provide voice output at different quality tiers |
| **STT** | Speech-to-Text | Runs on `orin-nano` as part of the Sensory Hub for voice input |
| **RAG** | Retrieval-Augmented Generation | Semantic search over documentation; Qdrant vector DB on `orin-nano` keeps context fresh |
| **VRAM** | Video RAM | Dedicated GPU memory; `z170n`'s GTX 1080 Ti provides fast inference without shared memory contention |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:57 AM EST.*
