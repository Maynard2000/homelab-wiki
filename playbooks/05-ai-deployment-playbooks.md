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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on discrete GPU VRAM, acting as the **Tier-1 Fast Tactician** for everyday code generation, ops tasks, and tool-loop calls. Configured via `z170n.yml` with `become: true` for system-level GPU driver access.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

The **Tier-2 Deep Strategist**. Deployed via `deploy-agx-llamacpp-qwen4.yml`, this service runs the Qwen4-35B-A3B model (UD-IQ4_XS quantization) with a 32,768-token context window. Key flags:

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0 -ctv q8_0` — quantized key/value cache tensors
- `-fa on` — flash attention enabled
- `--spec-type draft-mtp --spec-draft-n-max 2` — speculative decoding with multi-token prediction drafts
- `--load-mode mmap --lazy-mode on` — memory-mapped lazy loading for large model files

Listens on `0.0.0.0:8080`. Runs as user `maynard` under a system-level systemd unit (`llama-server.service`) with `Restart=always` and a 5-second restart delay.

### Kokoro TTS on `agx-orin`

A lightweight 82M-parameter ONNX text-to-speech sidecar deployed via `deploy-orin-kokoro.yml`. Served by a FastAPI app on port `8880` from `/opt/raphael-multimodal/tts/server.py`. It applies a **mathematically fitted Great Sage DSP** profile (`raphael_dsp.json`) with pitch lift, pre-emphasis, multi-tap reverb, and stereo widening—tuned to minimize MSE loss (0.201) for a crystalline voice character. Model and voice files are downloaded from the `kokoro-onnx` GitHub releases.

### GPT-SoVITS on `orin-nano`

A v2/v3 voice-cloning TTS engine deployed via `deploy-gpt-sovits.yml`. The playbook installs system audio libraries (ffmpeg, sox), clones the GPT-SoVITS repo, creates a Python venv, and installs JetPack 6 CUDA 12.6 PyTorch/Torchaudio wheels from a prebuilt `jp6-cu126` release. It force-locks cuDSS and cuSPARSELt runtime libraries to ensure CUDA availability on the ARM64 Jetson platform. Adapter models live at `/opt/raphael-multimodal/tts`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

All services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. The workflow:

1. **Inspect & commit** — playbook changes are reviewed and committed to Git before execution.
2. **Run playbook** — `ansible-playbook playbooks/<node>.yml` targets the node by hostname from `inventory.json`.
3. **Systemd units** — each service gets a `.service` file written by the playbook, then `daemon_reload`, `enabled: true`, and `state: started`.
4. **Handlers** — config changes trigger a `Restart` handler to apply updates without manual intervention.

### Port & Service Map

| Service | Port | Host |
|---|---|---|
| Raphael Runner | `8090` | `ai-master` |
| llama-server (Qwen4) | `8080` | `agx-orin` |
| Kokoro TTS | `8880` | `agx-orin` |
| llama-server (Qwen2.5) | varies | `z170n` |

### Data Flow & RAG Sync

The `orin-nano` node serves as the **Sensory & RAG Hub**, running Qdrant (vector database), `raphael-rag` for semantic search, and OtterWiki. Recent commits show:

- `sync_rag` now includes OtterWiki and syncs Qdrant on every commit
- Deleted document paths are sent during incremental sync to keep the vector store clean
- `rag_search` stays inline when verified lessons match, avoiding unnecessary round-trips

### Harness & Safety

The Raphael control plane uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted in a recent refactor. A watchdog with 2-stage stall abort and ticket deduplication prevents runaway loops. Secret redaction is enforced in logs, and the `TOOL SAFETY INVARIANT` is synced with `harness_policy.MUTATING_TOOLS` to ensure destructive operations are gated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All AI services are defined in Ansible playbooks—reproducible, version-controlled, no snowflake servers. |
| **TTS** | Text-to-Speech | Two engines (Kokoro, GPT-SoVITS) give Raphael voice output; Kokoro is fast/lightweight, GPT-SoVITS supports voice cloning. |
| **STT** | Speech-to-Text | Runs on `orin-nano` as part of the sensory hub, converting voice input to text for Raphael. |
| **RAG** | Retrieval-Augmented Generation | Semantic search over OtterWiki and lessons via Qdrant; keeps answers grounded in homelab knowledge. |
| **VRAM** | Video Random-Access Memory | Dedicated GPU memory; `z170n`'s GTX 1080 Ti provides discrete VRAM for fast inference. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:42 AM EST.*
