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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on discrete GPU VRAM, providing fast token generation for everyday coding tasks, tool-call loops, and operational queries. This is the **Tier-1 Fast Tactician**—low latency, high throughput.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. Key configuration:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (GGUF quantized, split across 2 shards)
- **Port:** `8080` bound to `0.0.0.0`
- **Context:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache)
- **Flash attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction with 2 draft tokens)
- **Lazy loading:** `--lazy-mode on` with `--load-mode mmap` for memory-efficient startup

Runs as a system-level systemd unit (`llama-server.service`) under user `maynard`, with `Restart=always` and a 5-second restart delay.

### Kokoro-82M TTS (`agx-orin`)

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight ONNX-based text-to-speech sidecar. It runs a FastAPI server on port `8880` using the Kokoro-82M model with a custom **Great Sage DSP** post-processing pipeline (pitch lift, pre-emphasis, multi-tap reverb, stereo widening). The DSP parameters are mathematically fitted and stored in `raphael_dsp.json`. Model files live at `/opt/raphael-multimodal/tts/kokoro/`.

### GPT-SoVITS v2/v3 TTS (`orin-nano`)

Deployed via `deploy-gpt-sovits.yml`, this is a higher-fidelity voice cloning TTS engine. It installs from the RVC-Boss GitHub repo into `/opt/gpt-sovits`, creates a Python venv with JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0), and locks cuDSS/cuSPARSELt runtime libraries for Jetson compatibility. The adapter directory is `/opt/raphael-multimodal/tts`.

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via Ansible playbooks in `~/homelab-iac`. The workflow is:

1. **Edit playbook** → commit to Git → run against target host
2. Ansible copies systemd unit files, downloads models, creates venvs
3. `systemctl daemon-reload && systemctl enable --now <service>`
4. Handlers restart services on config changes

### Network Topology & Ports

| Service | Host | Port | Protocol |
|---|---|---|---|
| Raphael Runner | `ai-master` | 8090 | HTTP (localhost) |
| llama-server (Tier-1) | `z170n` | 8080 | HTTP |
| llama-server (Tier-2) | `agx-orin` | 8080 | HTTP |
| Kokoro TTS | `agx-orin` | 8880 | HTTP |

The Raphael Runner on `ai-master` acts as the orchestrator—it routes requests to the appropriate inference backend based on task complexity. Simple tool loops hit `z170n` for speed; complex planning escalates to `agx-orin` for depth.

### Data Flow

- **RAG sync:** `sync_rag` runs on every commit, pushing document paths to Qdrant (vector DB) on `orin-nano`. Deleted document paths are sent during incremental sync to keep the index clean.
- **Harness state machine:** The Raphael harness uses a 4-phase state machine (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) with a 2-stage stall abort watchdog, ticket deduplication, and secret redaction.
- **Tool safety:** A `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated.

### Systemd & Persistence

- **System-level units** (`llama-server.service` on `agx-orin`): `WantedBy=multi-user.target`, `Restart=always`
- **User-level units** (Raphael Runner on `ai-master`): linger enabled via `loginctl enable-linger maynard`
- All units run as user `maynard` for consistent file ownership

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All AI services are declared in Ansible playbooks—no manual SSH installs. Reproducible, version-controlled, and auditable. |
| **TTS** | Text-to-Speech | Two engines deployed: Kokoro-82M (fast, lightweight) and GPT-SoVITS (higher fidelity, voice cloning). |
| **STT** | Speech-to-Text | Runs on `orin-nano` as part of the sensory hub—transcribes voice input before Raphael processes it. |
| **RAG** | Retrieval-Augmented Generation | Semantic search over indexed documents; `sync_rag` keeps Qdrant in sync on every commit. |
| **KV-cache** | Key-Value Cache |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:58 AM EST.*
