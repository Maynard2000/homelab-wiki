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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on the discrete GPU, providing fast token generation for everyday coding tasks, tool-call loops, and operational queries. This is the **Tier-1 Fast Tactician**—low latency, high throughput.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. Key configuration details:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF, stored at `/opt/models/UD-IQ4_XS/`)
- **Port:** `8080`, bound to `0.0.0.0`
- **Context:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache to save VRAM)
- **Flash attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction with 2 draft tokens)
- **Lazy loading:** `--lazy-mode on` with `--load-mode mmap` for memory-efficient startup
- **Systemd unit:** `/etc/systemd/system/llama-server.service`, runs as `maynard`, restarts on failure after 5 seconds

### Kokoro TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`. A lightweight 82M-parameter ONNX text-to-speech sidecar with a custom "Great Sage DSP" post-processing layer:

- **Model:** Kokoro-82M v1.0 (ONNX format) at `/opt/raphael-multimodal/tts/kokoro/`
- **Port:** `8880`
- **DSP:** Mathematically fitted parameters (`raphael_dsp.json`) including pitch lift (1.08), pre-emphasis, multi-tap reverb, and stereo widening—optimized to minimize MSE loss (0.201)
- **Server:** FastAPI app (`server.py`) using `kokoro-onnx` and `soundfile` in a shared multimodal venv

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`. A higher-fidelity voice cloning and TTS engine:

- **Root:** `/opt/gpt-sovits` with its own Python venv
- **CUDA:** JetPack 6 / CUDA 12.6 with PyTorch 2.8.0 (aarch64 wheels from `nicolofranceschi/jetson-wheels`)
- **Dependency locking:** Forces JetPack 6-compatible torch/torchaudio, pins `nvidia-cudss-cu12<0.6` and `cusparselt` to avoid runtime conflicts
- **Adapter directory:** `/opt/raphael-multimodal/tts` for Raphael integration

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via Ansible playbooks. The workflow:

1. **Inspect & commit** playbook changes to Git (Infrastructure as Code)
2. **Run** the playbook against the target host
3. **Systemd units** are written, daemon-reloaded, enabled, and started automatically
4. **Handlers** restart services only when configuration changes

### Data Flow & Routing

- **Raphael Runner** (`ai-master`) is the entry point—it routes requests to the appropriate inference backend based on task complexity
- **Tier-1 (z170n):** Fast, everyday queries and tool loops
- **Tier-2 (agx-orin):** Complex planning, multi-file code surgery, deep reasoning
- **TTS services** (Kokoro on agx-orin, GPT-SoVITS on orin-nano) handle voice synthesis
- **RAG:** `orin-nano` hosts Qdrant (vector DB) and `raphael-rag`; `agx-orin` maintains a Qdrant/RAG mirror. The `sync_rag` script runs on every commit, syncing OtterWiki and deleted document paths to keep embeddings current

### Key Ports

| Service | Port | Node |
|---|---|---|
| Raphael Runner | 8090 | `ai-master` |
| llama-server (Qwen4) | 8080 | `agx-orin` |
| Kokoro TTS | 8880 | `agx-orin` |

### Recent Hardening & Refactors

- **4-phase state machine:** The harness now follows PLAN → VALIDATE → EXECUTE → UPDATE_STATE, extracted as a clean refactor
- **2-stage stall abort:** Watchdog and ticket system hardened with deduplication, max-sequence IDs, and secret redaction
- **Tool safety invariant:** Synced with `harness_policy.MUTATING_TOOLS` to prevent unintended side effects
- **RAG sync improvements:** Incremental sync sends deleted document paths; OtterWiki included in every sync cycle

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All services are defined in Git-tracked Ansible playbooks—no manual SSH configuration |
| **TTS** | Text-to-Speech | Two engines (Kokoro, GPT-SoVITS) provide voice output for Raphael's responses |
| **STT** | Speech-to-Text | Runs on `orin-nano` for voice input transcription |
| **RAG** | Retrieval-Augmented Generation | Semantic search over local knowledge (OtterWiki)

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:22 PM EST.*
