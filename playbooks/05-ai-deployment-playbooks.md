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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on the discrete GPU, providing fast, high-throughput token generation for everyday coding tasks, tool-call loops, and operational queries. This is the **Tier-1 Fast Tactician**—the node that handles the bulk of routine AI work.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. It runs the Qwen4-35B-A3B model (a Mixture-of-Experts architecture with 35B total parameters but only ~3B active per token) quantized to IQ4_XS format. Key configuration details:

- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Port:** `8080`, bound to `0.0.0.0`
- **Context size:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache to save VRAM)
- **Flash attention:** `-fa on`
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction with 2 draft tokens)
- **Lazy loading:** `--lazy-mode on` with `--load-mode mmap` for memory-efficient startup

The systemd unit (`llama-server.service`) runs as user `maynard`, restarts on failure with a 5-second delay, and depends on `network-online.target` and `jetson-clocks.service`.

### Kokoro-82M TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight ONNX-based text-to-speech sidecar. It uses the Kokoro-82M model (82 million parameters) with a custom **Great Sage DSP** post-processing pipeline. The DSP parameters are mathematically fitted and include:

- Pitch lift (1.08×), pre-emphasis filtering
- Three-tap reverb (8.0ms, 15.5ms, 24.0ms with graduated gains)
- Stereo widening (6.8ms)

The server is a FastAPI app at `/opt/raphael-multimodal/tts/server.py` listening on port `8880`, running inside the multimodal virtualenv at `/opt/raphael-multimodal/venv`.

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`, this is a higher-fidelity TTS engine cloned from the RVC-Boss repository. It runs on JetPack 6 with CUDA 12.6, using pre-built aarch64 PyTorch 2.8.0 wheels. The playbook handles:

- System dependencies (ffmpeg, sox, CUDA libraries, cuDNN 9)
- A dedicated Python venv at `/opt/gpt-sovits/venv`
- Forced torch/torchaudio version locking to prevent JetPack 6 breakage
- cuDSS and cuSPARSELt runtime library pinning

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via Ansible playbooks in `~/homelab-iac`. The workflow is:

1. **Inspect & commit** — Playbook changes are reviewed and committed to Git before execution.
2. **Run playbook** — `ansible-playbook playbooks/<node>.yml` targets the specific host.
3. **Systemd manages lifecycle** — Each service gets a `.service` unit with `Restart=always` and `WantedBy=multi-user.target`.

### Data Flow & Routing

The Raphael Runner on `ai-master` acts as the orchestrator. It routes requests to the appropriate inference backend based on task complexity:

- **Fast tasks** (code completion, tool calls) → `z170n` llama-server (high token rate, discrete VRAM)
- **Deep reasoning** (multi-file surgery, complex planning) → `agx-orin` llama-server (32K context, MoE depth)
- **Speech output** → Kokoro TTS (`agx-orin:8880`) or GPT-SoVITS (`orin-nano`)

### RAG & Knowledge Sync

Recent commits show active RAG pipeline work:

- `sync_rag` now includes OtterWiki and syncs Qdrant on every commit
- Deleted document paths are sent during incremental sync
- `rag_search` stays inline when verified lessons match (avoiding unnecessary round-trips)

### Recent Hardening

- **2-stage stall abort** in the watchdog prevents hung inference from blocking the pipeline
- **Ticket dedup** with max-sequence IDs prevents duplicate action items
- **Secret redaction** ensures credentials never leak into logs or tickets
- **4-phase state machine** (`PLAN→VALIDATE→EXECUTE→UPDATE_STATE`) extracted into the harness for safer tool execution
- **Tool Safety Invariant** synced with `harness_policy.MUTATING_TOOLS` to prevent unauthorized mutations

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All AI services are defined in Ansible playbooks—reproducible, version-controlled, no snowflake servers |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B has 35B total params but only ~3B active per token, giving

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:14 PM EST.*
