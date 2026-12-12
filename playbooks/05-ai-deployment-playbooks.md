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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on discrete GPU VRAM, providing fast token generation for everyday coding and ops tasks. The playbook (`z170n.yml`) configures it as a system-level systemd service with `become: true`.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

A high-context deep-reasoning model deployed via `deploy-agx-llamacpp-qwen4.yml`. Key configuration:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (35B params, MoE architecture, IQ4_XS quantization)
- **Context:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache)
- **Flash Attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction)
- **Port:** `8080` on `0.0.0.0`
- **Systemd unit:** `/etc/systemd/system/llama-server.service`, runs as `maynard`, restarts on failure after 5s

### Kokoro TTS on `agx-orin`

A lightweight 82M-parameter ONNX text-to-speech engine deployed via `deploy-orin-kokoro.yml`. It runs as a FastAPI sidecar on port `8880` with a custom "Great Sage DSP" post-processing pipeline (pitch lift, pre-emphasis, multi-tap reverb) tuned via MSE loss fitting. Model files live at `/opt/raphael-multimodal/tts/kokoro/`.

### GPT-SoVITS on `orin-nano`

A v2/v3 voice-cloning TTS engine deployed via `deploy-gpt-sovits.yml`. It installs JetPack 6 CUDA 12.6 PyTorch wheels (pinned to avoid breakage), clones the RVC-Boss repository, and sets up a dedicated venv at `/opt/gpt-sovits/venv`. The playbook force-locks `nvidia-cudss` and `nvidia-cusparselt` runtime libraries to ensure CUDA compatibility on the ARM64 Jetson platform.

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via Ansible playbooks in `~/homelab-iac`. The workflow:

1. **Inspect & commit** playbook changes to Git (Infrastructure as Code)
2. **Run** the playbook against the target host (e.g., `ansible-playbook deploy-agx-llamacpp-qwen4.yml`)
3. **Systemd** manages the service lifecycle (start, restart, enable on boot)

### Data Flow & RAG Sync

Recent commits show the RAG pipeline is actively maintained:

- `sync_rag` now includes OtterWiki and sends deleted document paths during incremental sync
- Qdrant (vector database) is synced on every commit
- `rag_search` stays inline when verified lessons match (avoids unnecessary round-trips)

### Recent Hardening

- **Watchdog:** 2-stage stall abort prevents hung inference from blocking the pipeline
- **Ticket dedup:** max-seq IDs and secret redaction in ticket generation
- **Harness state machine:** refactored to 4-phase model (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **Tool safety:** `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`

### Node Roles (from ARCHITECTURE.md)

| Role | Hostname | Responsibilities |
|---|---|---|
| Control Plane | `ai-master` | Stateless Raphael control plane, Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Fast triage router, STT/TTS, Qdrant + RAG, OtterWiki, NFS |
| Tier-1 Fast Tactician | `z170n` | Bare-metal GPU inference for fast code & ops tasks |
| Tier-2 Deep Strategist | `agx-orin` | High-context deep reasoning, Qdrant/RAG mirror, vision/ML |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All services are defined in Ansible playbooks committed to Git—no manual SSH config |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B uses MoE architecture (35B total params, fewer active per token) for efficiency |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized to `q8_0` here to save VRAM |
| **TTS** | Text-to-Speech | Kokoro and GPT-SoVITS convert text to voice locally |
| **STT** | Speech-to-Text | Runs on `orin-nano` for voice input transcription |
| **RAG** | Retrieval-Augmented Generation | Semantic search over documents to ground LLM responses |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing Kokoro to run efficiently on ARM64 |
| **DSP** | Digital Signal Processing | The "Great Sage DSP" applies pitch/reverb post-processing to TTS output |
| **MTP** | Multi-Token Prediction | Speculative decoding technique (`--spec-type draft-mtp`) that speeds up generation |
| **VRAM** | Video RAM | Dedicated GPU memory; `z170n`'s GTX 1080 Ti provides fast discrete VRAM for inference |
| **NFS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:12 AM EST.*
