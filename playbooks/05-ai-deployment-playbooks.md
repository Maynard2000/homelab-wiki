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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on the discrete GPU, providing fast token generation for everyday code tasks, tool loops, and operational queries. This is the **Tier-1 Fast Tactician**—the go-to endpoint for high-throughput, low-latency work.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. It serves the Qwen4-35B-A3B model (a Mixture-of-Experts architecture) with a 32 768-token context window, CUDA acceleration, and speculative decoding (`--spec-type draft-mtp`). Key flags:

- `-ngl 99` — offload all layers to GPU
- `-ctk q8_0 -ctv q8_0` — 8-bit quantized key/value cache
- `-fa on` — flash attention enabled
- `--load-mode mmap --lazy-mode on` — memory-mapped lazy loading
- `--parallel 1 --slots --metrics` — single-slot with metrics endpoint

Listens on `0.0.0.0:8080`. Runs as a system-level systemd unit (`llama-server.service`) under `maynard`, restarting automatically on failure with a 5-second delay.

### Kokoro TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight 82M-parameter ONNX text-to-speech sidecar with a custom **Great Sage DSP** post-processing chain. The server (`/opt/raphael-multimodal/tts/server.py`) is a FastAPI app on port `8880` that loads the Kokoro-82M model and applies mathematically fitted DSP parameters (pitch lift, pre-emphasis, multi-tap reverb, stereo widening) to produce the signature "crystalline" voice output.

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`, this is a higher-fidelity TTS engine using the GPT-SoVITS v2/v3 architecture. The playbook installs JetPack 6 CUDA 12.6 PyTorch wheels (pinned to `torch 2.8.0` for aarch64), clones the repository, creates a dedicated venv, and force-locks compatible cuDSS/cuSPARSELt runtime libraries to prevent dependency drift on the ARM64 platform.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. The workflow is:

1. **Inspect & commit** — playbook changes are reviewed and committed to Git before execution.
2. **Run playbook** — `ansible-playbook playbooks/<node>.yml` targets the node by hostname from `inventory.json`.
3. **Systemd integration** — each service gets a `.service` unit file, `daemon_reload`, and `enabled: true` so it survives reboots.

### Data Flow & Routing

- **Raphael Runner** (`ai-master`) is the entry point. It routes requests to the appropriate inference tier based on task complexity.
- **Tier-1 (`z170n`)** handles fast code generation, tool calls, and routine queries.
- **Tier-2 (`agx-orin`)** handles deep reasoning, multi-file surgery, and complex planning.
- **TTS services** (`agx-orin` Kokoro, `orin-nano` GPT-SoVITS) convert text responses to speech for voice interfaces.
- **RAG & semantic search** runs on `orin-nano` with Qdrant vector database and `raphael-rag`, synced on every commit via `sync_rag`.

### Recent Hardening & Refactors

- **4-phase state machine** — the harness now follows PLAN → VALIDATE → EXECUTE → UPDATE_STATE, improving reliability of tool execution.
- **2-stage stall abort** — watchdog detects and aborts stalled operations with ticket deduplication and max-seq IDs.
- **Secret redaction** — sensitive values are scrubbed from logs and ticket output.
- **RAG sync improvements** — deleted document paths are sent during incremental sync; OtterWiki is included in `sync_rag` and Qdrant syncs on every commit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All services are defined in version-controlled Ansible playbooks, not manually configured. |
| **TTS** | Text-to-Speech | Kokoro and GPT-SoVITS convert Raphael's text responses into audible speech. |
| **STT** | Speech-to-Text | Voice input transcription runs locally on `orin-nano`. |
| **RAG** | Retrieval-Augmented Generation | Semantic search over documentation feeds context to the LLM for better answers. |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B uses MoE architecture—only a subset of parameters activate per token, giving large-model quality with smaller compute. |
| **VRAM** | Video RAM | Dedicated GPU memory; `z170n`'s GTX 1080 Ti provides fast inference on discrete VRAM. |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during generation; quantized to `q8_0` on `agx-orin` to save memory. |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing Kokoro-82M to run efficiently on ARM64 Jetson hardware. |
| **DSP** | Digital Signal Processing | Post-processing (pitch

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:28 PM EST.*
