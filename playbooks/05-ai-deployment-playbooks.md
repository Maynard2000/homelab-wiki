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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on the discrete GPU, providing fast, high-throughput token generation for everyday coding tasks, tool-call loops, and operational queries. This is the **Tier-1 Fast Tactician**—the go-to endpoint for latency-sensitive work.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. Key configuration details:

- **Model:** Qwen4-35B-A3B quantized to UD-IQ4_XS (split across two GGUF shards)
- **Bind:** `0.0.0.0:8080` (accessible on LAN/Tailscale)
- **Context:** 32,768 tokens with `-fa on` (flash attention)
- **KV-cache quantization:** `-ctk q8_0 -ctv q8_0` (8-bit key/value cache)
- **Speculative decoding:** `--spec-type draft-mtp --spec-draft-n-max 2` (multi-token prediction with 2 draft tokens)
- **Offloading:** `-ot per_layer_token_embd=<redacted>` (selective tensor offload)
- **Parallelism:** `--parallel 1 --slots --metrics`
- **Systemd unit:** `/etc/systemd/system/llama-server.service`, runs as `maynard`, restarts on failure after 5 seconds

### Kokoro TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight 82M-parameter ONNX text-to-speech sidecar with a custom "Great Sage DSP" post-processing chain. It runs as a FastAPI server on port `8880` inside `/opt/raphael-multimodal/venv`. The DSP parameters (pitch lift, pre-emphasis, multi-tap reverb, stereo widening) are mathematically fitted and stored in `raphael_dsp.json`, giving the synthesized voice a distinctive crystalline character.

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`, this is a higher-fidelity TTS engine supporting voice cloning. It runs in a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0). The playbook installs system audio libraries (ffmpeg, sox), locks cuDSS/cuSPARSELt runtime libs, and verifies CUDA availability post-install.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are provisioned declaratively via **Ansible playbooks** in `~/homelab-iac`. The workflow is:

1. Edit playbook YAML in Git
2. Commit and inspect the diff
3. Run `ansible-playbook` against the target host
4. Services restart via systemd handlers

Each playbook uses `become: true` for system-level tasks (systemd units, apt packages) and `become: false` for user-space operations (git clones, pip installs).

### Data Flow & Escalation

```
User Query → ai-master (Raphael Runner :8090)
  ├─ Simple/tool-loop → z170n llama-server (fast, 14B)
  └─ Complex planning → agx-orin llama-server (deep, 35B)
       └─ Voice output → agx-orin Kokoro (:8880) or orin-nano GPT-SoVITS
```

The Raphael Runner acts as the **control plane**—it never loads model weights itself. It routes requests to the appropriate inference tier based on task complexity, then streams responses back to the user.

### Recent Hardening & Refactors

- **4-phase state machine:** The harness was refactored into PLAN → VALIDATE → EXECUTE → UPDATE_STATE phases for safer tool execution.
- **Tool safety invariant:** Synced with `harness_policy.MUTATING_TOOLS` to prevent accidental destructive operations.
- **Watchdog improvements:** 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction in logs.
- **RAG sync:** `sync_rag` now includes OtterWiki, sends deleted document paths during incremental syncs, and syncs Qdrant on every commit.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All AI services are defined in version-controlled Ansible YAML—no manual SSH setup |
| **TTS** | Text-to-Speech | Kokoro and GPT-SoVITS convert text responses into spoken audio |
| **STT** | Speech-to-Text | Runs on `orin-nano` for voice input transcription |
| **RAG** | Retrieval-Augmented Generation | Semantic search over local docs feeds context to the LLM |
| **KV-cache** | Key-Value Cache | Stores attention state during inference; quantized to q8_0 on agx-orin to save VRAM |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp |
| **ONNX** | Open Neural Network Exchange | Portable model format used by Kokoro for efficient CPU/GPU inference |
| **DSP** | Digital Signal Processing | Post-processing chain (pitch, reverb, stereo) applied to TTS output |
| **VRAM** | Video RAM | Dedicated GPU memory; z170n's GTX 1080 Ti has discrete VRAM for fast inference |
| **MoE** | Mixture of Experts | Architecture pattern (Qwen4-3

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:41 AM EST.*
