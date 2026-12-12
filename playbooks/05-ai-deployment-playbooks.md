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

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the Qwen2.5-Coder-14B model with all layers offloaded to the GTX 1080 Ti's discrete VRAM (`-ngl 99`). This is the **Tier-1 Fast Tactician**—optimized for high token throughput on everyday code generation, ops tasks, and tool-loop calls.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

Deployed via `deploy-agx-llamacpp-qwen4.yml`, this is the **Tier-2 Deep Strategist**. Key configuration:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (quantized GGUF, 2 shards)
- **Port:** `8080` on `0.0.0.0`
- **Context:** 32,768 tokens
- **KV-cache quantization:** `q8_0` for both keys and values (`-ctk q8_0 -ctv q8_0`)
- **Flash attention:** enabled (`-fa on`)
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp --spec-draft-n-max 2`)
- **Lazy loading:** `--lazy-mode on` with `mmap` load mode for memory efficiency
- **Parallelism:** 1 slot with metrics exposed

The service runs as user `maynard`, restarts on failure after 5 seconds, and depends on `network-online.target` and `jetson-clocks.service`.

### Kokoro TTS on `agx-orin`

A lightweight 82M-parameter ONNX text-to-speech sidecar deployed via `deploy-orin-kokoro.yml`. It runs as a FastAPI server on port `8880` inside `/opt/raphael-multimodal/venv`. The model is post-processed with a **fitted Great Sage DSP** profile (`raphael_dsp.json`) that applies:

- Pitch lift (1.08×) and pre-emphasis (0.085)
- Three-tap reverb (8.0ms, 15.5ms, 24.0ms with graduated gains)
- Stereo widening (6.8ms)

This gives Raphael's voice a distinctive crystalline character while keeping inference fast on the Jetson's integrated GPU.

### GPT-SoVITS on `orin-nano`

A heavier voice-cloning TTS engine deployed via `deploy-gpt-sovits.yml`. It clones the GPT-SoVITS repository, creates a Python venv with JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0), and force-locks compatible cuDSS/cuSPARSELt runtime libraries. The playbook verifies CUDA availability at the end of provisioning. This serves as the high-fidelity voice synthesis option on the Sensory & RAG Hub node.

---

## 3. How It's Wired Together

### Deployment Flow

All services are provisioned declaratively via Ansible playbooks in `~/homelab-iac`. The controller (`ai-master`) pushes configurations to each node. Playbooks are inspected and committed to Git before execution—full **Infrastructure as Code (IaC)** discipline.

### Data Flow & Escalation

1. **User query** hits the Raphael Runner on `ai-master` (port 8090).
2. **Simple tasks** (code snippets, ops commands) route to `z170n`'s llama-server for fast token generation.
3. **Complex planning** (multi-file refactors, deep reasoning) escalates to `agx-orin`'s Qwen4-35B with its 32K context window.
4. **Voice output** routes to either Kokoro (fast, on `agx-orin:8880`) or GPT-SoVITS (high-fidelity, on `orin-nano`) depending on latency requirements.
5. **RAG search** uses Qdrant vector databases on `orin-nano` (primary) and `agx-orin` (mirror), synced via `sync_rag` on every commit.

### Recent Hardening (from Git history)

- **2-stage stall abort** in the watchdog prevents runaway inference loops.
- **Ticket dedup and max-seq IDs** ensure idempotent task tracking.
- **Secret redaction** in logs prevents credential leakage.
- **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) extracted into the harness for safer tool execution.
- **Incremental RAG sync** now sends deleted document paths and includes OtterWiki content.

### systemd Units

Every service runs as a systemd unit with `Restart=always` and `WantedBy=multi-user.target`. The Raphael Runner uses user-level linger; GPU services run as system-level units under user `maynard`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All AI services are declared in Ansible playbooks—reproducible, version-controlled, no snowflake servers. |
| **LLM** | Large Language Model | The core workload: Qwen2.5-Coder-14B and Qwen4-35B-A3B serve as reasoning engines. |
| **TTS** | Text-to-Speech | Kokoro and GPT-SoVITS convert Raphael's text responses into spoken audio. |
| **STT** | Speech-to-Text | Runs on `orin-nano` for voice input triage. |
| **RAG** | Retrieval-Augmented Generation | Qdrant vector DBs provide semantic search over homelab docs before LLM inference. |
| **KV-cache** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:32 PM EST.*
