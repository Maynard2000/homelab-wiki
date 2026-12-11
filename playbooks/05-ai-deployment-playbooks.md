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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on dedicated discrete VRAM, providing fast token generation for everyday code queries, tool loops, and operational tasks. This is the **Tier-1 Fast Tactician**—high throughput, low latency for routine work.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. Key configuration:

- **Model:** Qwen4-35B-A3B (UD-IQ4_XS quantization, 2-file GGUF split)
- **Port:** `8080` on `0.0.0.0` (LAN-accessible)
- **Context:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache)
- **Flash attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction with 2 draft tokens)
- **Lazy loading:** `--load-mode mmap --lazy-mode on` (memory-mapped, on-demand weight loading)
- **Parallelism:** `--parallel 1 --slots --metrics`

Runs as a system-level systemd unit (`llama-server.service`) under user `maynard`, with `Restart=always` and `RestartSec=5` for resilience.

### Kokoro TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight **Kokoro-82M ONNX** text-to-speech sidecar with a custom "Great Sage DSP" post-processing chain. Key details:

- **Port:** `8880`
- **Model:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` (82M parameter ONNX model)
- **DSP parameters** (`raphael_dsp.json`): pitch lift 1.08, pre-emphasis 0.085, 3-tap reverb (8.0/15.5/24.0 ms), stereo widening 6.8 ms, MSE loss 0.20101
- **Served via:** FastAPI (`server.py`) in `/opt/raphael-multimodal/venv`
- **Dependencies:** `kokoro-onnx`, `soundfile`, `numpy`

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`, this is a higher-fidelity TTS engine for voice cloning and expressive synthesis:

- **Root:** `/opt/gpt-sovits` with dedicated Python venv
- **PyTorch:** JetPack 6 CUDA 12.6 wheels (torch 2.8.0, torchaudio 2.8.0 for aarch64)
- **System deps:** ffmpeg, sox, libopenblas, CUDA 12.6 libraries, cuDNN 9
- **Force-locked runtime:** `nvidia-cudss-cu12<0.6`, `nvidia-cusparselt-cu12` pinned to prevent CUDA runtime conflicts
- **Adapter directory:** `/opt/raphael-multimodal/tts`

---

## 3. How It's Deployed & Wired Together

### Deployment Flow

All services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. The workflow:

1. **Inspect & commit** playbook changes to Git before execution (IaC discipline)
2. **Run playbook** targeting the specific host (`hosts: agx-orin`, `hosts: orin-nano`, etc.)
3. **systemd units** are written as templated content blocks, then `daemon_reload` + `enabled: true` + `state: started`
4. **Handlers** restart services on config changes (e.g., `Restart llama-server`)

### Data Flow & Integration

- **Raphael Runner** (`ai-master`) routes requests to the appropriate inference backend based on task complexity
- **RAG sync:** `sync_rag` runs on every commit, syncing document paths to Qdrant (vector DB on `orin-nano`), with deleted document paths sent during incremental syncs
- **OtterWiki** is included in `sync_rag` and Qdrant sync on every commit
- **RAG search** stays inline when verified lessons match (recent optimization)
- **TTS pipeline:** Raphael sends text → Kokoro (fast, on `agx-orin:8880`) or GPT-SoVITS (high-fidelity, on `orin-nano`) depending on voice requirements

### Recent Hardening & Refactors

- **4-phase state machine** extracted in harness: `PLAN → VALIDATE → EXECUTE → UPDATE_STATE`
- **Tool safety invariant** synced with `harness_policy.MUTATING_TOOLS`
- **Watchdog:** 2-stage stall abort, ticket dedup, max-seq IDs, and secret redaction

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All services are declaratively defined in Ansible playbooks—no manual SSH config |
| **TTS** | Text-to-Speech | Kokoro and GPT-SoVITS convert Raphael's text responses to audio |
| **STT** | Speech-to-Text | Voice input transcription runs locally on `orin-nano` |
| **RAG** | Retrieval-Augmented Generation | Semantic search over local docs feeds context to LLMs |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:44 PM EST.*
