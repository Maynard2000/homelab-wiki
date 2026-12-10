# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks in `~/homelab-iac`. Each node runs specialized inference workloads—LLM serving, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture follows a **right-sized inference** philosophy: everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). All inference runs 100% locally on the LAN and over Tailscale HTTPS.

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| `ai-master` | `ai-master.yml` | Raphael Runner (FastAPI) |
| `z170n` | `z170n.yml` | llama-server (Qwen2.5-Coder-14B) |
| `agx-orin` | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B-A3B), Kokoro TTS |
| `orin-nano` | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine |

---

## 2. What Each Service Does

### Raphael Runner (`ai-master`)

The central web interface and AI gateway. A FastAPI app served by uvicorn on `127.0.0.1:8090` that handles routing, tool registries, and state management—never heavy model weights or vector databases. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on `z170n` (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the **Qwen2.5-Coder-14B-Instruct-Q4_K_M** model with a 24 576-token context window, bound to `0.0.0.0:8080`. This is the high-throughput workhorse for everyday queries and tool loops. The playbook compiles llama.cpp from source with CUDA architecture `61` (Pascal), installs build dependencies, and manages the model file at `/home/maynard/ai-stack/models/`.

### llama-server on `agx-orin` (Qwen4-35B-A3B)

A heavier reasoning model deployed via CUDA on the Jetson AGX Orin. Key configuration:

- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS` (split GGUF, 2 shards)
- **Context:** 32 768 tokens
- **Port:** `8080` on `0.0.0.0`
- **Flags:** `-ngl 99` (full GPU offload), `-fa on` (flash attention), `-ctk q8_0 -ctv q8_0` (quantized KV cache), `--spec-type draft-mtp` with 2 draft tokens for speculative decoding, `--parallel 1`, `--slots`, `--metrics`
- **Systemd unit:** `/etc/systemd/system/llama-server.service`, runs as `maynard`, restarts on failure after 5 s

### Kokoro TTS on `agx-orin`

A lightweight text-to-speech sidecar using **Kokoro-82M** (ONNX) with a custom "Great Sage DSP" post-processing layer. Deployed at `/opt/raphael-multimodal/tts/` on port `8880`. The DSP parameters (pitch lift, pre-emphasis, multi-tap reverb) are mathematically fitted and stored in `raphael_dsp.json`. The server is a FastAPI app running inside the multimodal venv.

### GPT-SoVITS on `orin-nano`

A v2/v3 voice-cloning TTS engine cloned from `RVC-Boss/GPT-SoVITS` into `/opt/gpt-sovits/repo`. Runs in a dedicated Python 3.10 venv with JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels (aarch64). The playbook force-locks `torch`, `torchaudio`, `cuDSS`, and `cuSPARSELt` to prevent pip from pulling incompatible upstream builds, then verifies CUDA availability at deploy time.

---

## 3. How It Is Deployed & Wired Together

### Deployment Flow

All services are provisioned declaratively via Ansible playbooks in `~/homelab-iac/playbooks/`. The workflow is:

1. **Inspect & commit** playbook changes to Git before execution.
2. **Run the playbook** against the target host (e.g., `ansible-playbook playbooks/z170n.yml`).
3. Playbooks install dependencies, download models, write systemd unit files, and enable/start services.

### Service & Port Summary

| Service | Host | Port | Protocol |
|---------|------|------|----------|
| Raphael Runner | `ai-master` | 8090 | HTTP (localhost) |
| llama-server (14B) | `z170n` | 8080 | HTTP (OpenAI-compat) |
| llama-server (35B) | `agx-orin` | 8080 | HTTP (OpenAI-compat) |
| Kokoro TTS | `agx-orin` | 8880 | HTTP |
| GPT-SoVITS | `orin-nano` | — | HTTP |

### Data Flow

- **Raphael Runner** (`ai-master`) acts as the orchestrator. It routes user queries to the appropriate inference backend based on task complexity.
- **`z170n`** handles fast, everyday queries and tool loops (high token throughput on discrete VRAM).
- **`agx-orin`** handles complex planning and multi-file code surgery (deep reasoning with 32K context).
- **TTS services** (`agx-orin` Kokoro, `orin-nano` GPT-SoVITS) provide voice output for spoken responses.
- All traffic stays on the LAN and over Tailscale HTTPS—no external API calls.

### Systemd & Persistence

Every inference service runs as a **system-level** systemd unit (`/etc/systemd/system/`) under user `maynard`, with `Restart=always` and `WantedBy=multi-user.target`. The Raphael Runner on `ai-master` runs as a **user-level** service with linger enabled. This ensures all services survive reboots without manual intervention.

### Recent Changes

- **`reset_sandbox` tool** added to the mutating-tools confirmation gate, wired to `homelab-iac` inventory with boot-timestamp verification for immutable overlayroot resets.
- **`create_tool` hardening:** fence/think stripping and syntax retry logic improved.
- **Worker rename:** `pi4-worker-01` renamed to `worker-01` across telemetry metadata, triage, and inventory.
- **Hang-watchdog:** 180 s background watchdog wired into task heartbeats and the ticket engine.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:32 PM EST.*
