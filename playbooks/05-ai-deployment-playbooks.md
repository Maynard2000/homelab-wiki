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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model on the discrete GPU, providing fast, high-throughput token generation for everyday coding tasks and tool-loop calls. This is the **Tier-1 Fast Tactician**—the first model consulted for routine operations.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. Key configuration details:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (split across 2 GGUF shards)
- **Port:** `8080`, bound to `0.0.0.0`
- **Context:** 32,768 tokens
- **GPU offload:** `-ngl 99` (all layers to GPU)
- **KV-cache quantization:** `q8_0` for both keys and values (`-ctk q8_0 -ctv q8_0`)
- **Flash attention:** enabled (`-fa on`)
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp --spec-draft-n-max 2`)
- **Lazy loading:** `--load-mode mmap --lazy-mode on` for memory-efficient startup
- **Parallelism:** single slot (`--parallel 1`) with metrics enabled

The systemd unit (`llama-server.service`) runs as user `maynard`, depends on `network-online.target` and `jetson-clocks.service`, and restarts automatically after 5 seconds on failure.

### Kokoro TTS on `agx-orin`

Deployed via `deploy-orin-kokoro.yml`, this is a lightweight **Kokoro-82M ONNX** text-to-speech sidecar with a custom "Great Sage DSP" post-processing layer. It runs as a FastAPI server on port `8880` inside `/opt/raphael-multimodal/venv`. The DSP parameters (pitch lift, pre-emphasis, multi-tap reverb, stereo width) are mathematically fitted and stored in `raphael_dsp.json`, giving Raphael's voice a distinctive crystalline quality.

### GPT-SoVITS on `orin-nano`

Deployed via `deploy-gpt-sovits.yml`, this is a heavier voice-cloning TTS engine (v2/v3) running on the Orin Nano. The playbook:

- Installs CUDA 12.6 libraries, cuDNN 9, FFmpeg, SoX, and build tools
- Clones the GPT-SoVITS repo from GitHub
- Creates a Python venv with JetPack 6-specific PyTorch 2.8.0 and Torchaudio wheels (pre-built for `aarch64` + CUDA 12.6)
- Force-locks `nvidia-cudss-cu12` and `nvidia-cusparselt-cu12` to prevent dependency drift
- Validates CUDA availability at the end of provisioning

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via **Ansible playbooks** (Infrastructure as Code). The workflow:

1. Playbooks live in `~/homelab-iac/playbooks/`
2. Each playbook targets a specific host group (`hosts: agx-orin`, `hosts: orin-nano`, etc.)
3. Node addresses resolve dynamically from `inventory.json` and `profile_infra.yaml`
4. Services are installed as **systemd units** with `Restart=always` for resilience
5. Handlers trigger `daemon_reload` + `restart` on config changes

### Data Flow & Escalation

```
User Query → ai-master (Raphael Runner :8090)
  ├─ Simple/tool-loop → z170n llama-server (fast, high token rate)
  └─ Complex planning → agx-orin llama-server :8080 (deep reasoning)
       └─ Voice output → agx-orin Kokoro :8880 or orin-nano GPT-SoVITS
```

### RAG Sync Pipeline

Recent commits show the RAG (Retrieval-Augmented Generation) pipeline is actively maintained:

- `sync_rag` now sends **deleted document paths** during incremental syncs (commit `dfe0085`)
- **OtterWiki** is included in `sync_rag` and Qdrant is synced on every commit (commit `aafa184`)
- `rag_search` stays inline when verified lessons match (commit `c3af6f0`)

### Harness & Safety

The AI harness has been refactored into a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`, commit `3b90bcc`). A tool safety invariant is synced with `harness_policy.MUTATING_TOOLS` (commit `f29edaa`), and the watchdog implements 2-stage stall abort with ticket deduplication and secret redaction (commit `dac8ccd`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All services are defined in Ansible YAML—no manual SSH config |
| **RAG** | Retrieval-Augmented Generation | Lets Raphael search local docs before answering; synced via `sync_rag` |
| **TTS** | Text-to-Speech | Two engines (Kokoro, GPT-SoVITS) give Raphael a voice |
| **STT** | Speech-to-Text | Paired with TTS on `orin-nano` for voice input |
| **KV-cache** | Key-Value Cache | Stores attention keys/values during inference; quantized to `q8_0` on

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:26 AM EST.*
