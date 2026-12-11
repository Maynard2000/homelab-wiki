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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on discrete GPU VRAM, providing fast token generation for everyday coding and ops tasks. The playbook (`z170n.yml`) configures it as a system-level service with `become: true`.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**—a high-context reasoning model for complex planning and multi-file code surgery. Key configuration:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF, loaded from `/opt/models/UD-IQ4_XS/`)
- **Port:** `8080` on `0.0.0.0` (LAN-accessible)
- **Context:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **Quantized KV-cache:** `-ctk q8_0 -ctv q8_0` (reduces VRAM for long contexts)
- **Flash Attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (MTP draft model accelerates generation)
- **Lazy loading:** `--lazy-mode on` with `--load-mode mmap` (memory-mapped model files)
- **Parallel slots:** `--parallel 1 --slots --metrics`

Runs as user `maynard`, restarts on failure (`Restart=always`, `RestartSec=5`), ordered after `network-online.target` and `jetson-clocks.service`.

### Kokoro-82M TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight **82M-parameter ONNX text-to-speech** sidecar. It runs a FastAPI server (`server.py`) on port `8880` inside `/opt/raphael-multimodal/venv`. The model uses the `kokoro-onnx` Python package with a custom **Great Sage DSP** post-processing chain—mathematically fitted parameters (`raphael_dsp.json`) including pitch lift (1.08), pre-emphasis, multi-tap reverb, and stereo widening to give Raphael's voice a distinctive crystalline character.

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`, this is a heavier voice cloning/synthesis engine. The playbook:

1. Installs system audio libraries (`ffmpeg`, `sox`, CUDA 12.6 libs, cuDNN 9)
2. Clones the GPT-SoVITS repo from GitHub
3. Creates a Python venv with **JetPack 6 CUDA 12.6 PyTorch wheels** (torch 2.8.0, torchaudio 2.8.0 for aarch64)
4. Force-locks `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` to prevent dependency drift
5. Validates CUDA availability at the end of provisioning

The adapter directory lives at `/opt/raphael-multimodal/tts`, integrating with the broader multimodal stack.

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. The workflow:

1. **Inventory & profiles** — Node addresses resolve from `inventory.json` and `profile_infra.yaml`
2. **Playbook execution** — Each node has a dedicated playbook (or multiple for multi-service nodes like `agx-orin`)
3. **Systemd integration** — Services are written as unit files, enabled, and started via `ansible.builtin.systemd` with `daemon_reload: true`
4. **Handler-driven restarts** — Config changes trigger `notify: Restart llama-server` handlers

### Data Flow & RAG Sync

Recent commits show the RAG pipeline is actively maintained:

- **`sync_rag`** runs on every commit, syncing document paths to Qdrant (vector DB)
- **Deleted document paths** are sent during incremental sync to keep the index clean
- **OtterWiki** is included in `sync_rag` and synced to Qdrant on every commit
- **`rag_search`** stays inline when verified lessons match (avoiding redundant lookups)

### Harness & Tool Safety

The Raphael control plane uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted in a recent refactor. A **TOOL SAFETY INVARIANT** is synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated. The watchdog implements **2-stage stall abort** with ticket deduplication, max-sequence IDs, and secret redaction for safe logging.

### Network Topology

| Node | Role | Key Ports |
|---|---|---|
| `ai-master` | Control Plane | `8090` (Raphael Runner, localhost) |
| `z170n` | Tier-1 Fast Tactician | llama-server (OpenAI-compat) |
| `agx-orin` | Tier-2 Deep Strategist | `8080` (llama), `8880` (Kokoro TTS) |
| `orin-nano` | Sensory & RAG Hub | GPT-SoVITS, Qdrant, STT/TTS |

All inter-node communication runs over the LAN and Tailscale HTTPS. The `orin-nano` also serves as the **Qdrant + RAG hub** and NFS provider, making it the sensory and retrieval backbone of the system.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:10 AM EST.*
