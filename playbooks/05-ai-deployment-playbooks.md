# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks. Each node runs specialized inference workloads—LLM serving, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture spans four machines: **ai-master** (control plane), **z170n** (GPU inference), **agx-orin** (Jetson AGX Orin), and **orin-nano** (edge TTS).

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| `ai-master` | `ai-master.yml` | Raphael Runner (FastAPI), Python venv |
| `z170n` | `z170n.yml` | llama-server (GTX 1080 Ti) |
| `agx-orin` | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B), Kokoro TTS |
| `orin-nano` | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine |

---

## 2. What Each Service Does

### Raphael Runner (ai-master)

The central web interface. A FastAPI app served by uvicorn on `127.0.0.1:8090` that acts as the homelab's AI gateway. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on z170n (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the **Qwen2.5-Coder-14B-Instruct-Q4_K_M** quantized model with full GPU offload (`--n-gpu-layers 99`) on the GTX 1080 Ti.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 24 576 tokens
- **KV-cache:** `q8_0` quantized for both K and V
- **Chat template:** `qwen2.5-coder-tools.jinja` (Jinja-enabled via `--jinja`)
- **Alias:** `qwen2.5-coder-14b`
- **Parallelism:** 1 slot (`--parallel 1`)
- **Systemd unit:** `llama-server.service` (system-level, `Restart=always`, `RestartSec=5`)
- **VRAM guard:** The playbook explicitly stops and disables `snap.ollama.listener` to prevent it from competing for GPU VRAM

### llama-server on agx-orin (Qwen4-35B-A3B)

A CUDA-accelerated inference server on the Jetson AGX Orin serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (split across two GGUF shards). This is the heaviest model in the stack.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 32 768 tokens
- **KV-cache:** `q8_0` for both K and V (`-ctk q8_0 -ctv q8_0`)
- **Flash attention:** enabled (`-fa on`)
- **Load mode:** `mmap` with `--lazy-mode on` for memory-efficient startup
- **Offload:** `-ngl 99` (full GPU), with token embeddings pinned to CPU (`-ot per_layer_token_embd=CPU`)
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp --spec-draft-n-max 2`)
- **Metrics & slots:** `--slots --metrics` enabled for observability
- **Systemd unit:** `llama-server.service` (system-level, ordered after `jetson-clocks.service`)

### Kokoro-82M TTS (agx-orin)

A lightweight ONNX-based text-to-speech sidecar running on the same AGX Orin. Uses the **Kokoro-82M** model with a custom "Great Sage Crystalline DSP" post-processing pipeline.

- **Port:** `8880`
- **Model files:** `kokoro-v1.0.onnx` + `voices-v1.0.bin` in `/opt/raphael-multimodal/tts/kokoro/`
- **DSP config:** `raphael_dsp.json` with fitted pitch lift (1.08), pre-emphasis, multi-tap reverb, and stereo widening
- **Runtime:** FastAPI server in the `/opt/raphael-multimodal/venv` virtualenv
- **Dependencies:** `kokoro-onnx`, `soundfile`

### GPT-SoVITS v2/v3 TTS (orin-nano)

A full voice-cloning TTS engine on the Orin Nano edge device. Clones the GPT-SoVITS repository and builds a Python 3.10 virtualenv with JetPack 6 CUDA 12.6 PyTorch wheels.

- **Root:** `/opt/gpt-sovits`
- **Venv:** `/opt/gpt-sovits/venv`
- **Adapter dir:** `/opt/raphael-multimodal/tts`
- **PyTorch:** 2.8.0 (JetPack 6 aarch64 wheels from `nicolofranceschi/jetson-wheels`)
- **CUDA libs:** cuDNN 9, CUDA 12.6, cupti, cuDSS, cuSPARSELt
- **Audio deps:** ffmpeg, sox, libsox-fmt-all
- **Lock file:** `.jp6_cudss0_locked` prevents re-installation of mismatched torch versions

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—verified with `--check --diff` before apply. Playbooks handle dependency installation, directory creation, model downloads, systemd unit generation, and service enablement.

### Data Flow

```
User → ai-master (Raphael Runner :8090)
         ├→ z170n llama-server :8080 (Qwen2.5-Coder-14B)
         ├→ agx-orin llama-server :8080 (Qwen4-35B-A3B)
         └→ agx-orin Kokoro TTS :8880
              orin-nano GPT-SoVITS (voice cloning)
```

The Raphael Runner on ai-master acts as the orchestrator, routing inference requests to the appropriate backend based on model selection. Recent commits add **mode-aware Auto routing** and **dynamic LLM nodes**, allowing the orchestrator to select between z170n and agx-orin based on workload characteristics.

### Key Ports Summary

| Service | Host | Port |
|---------|------|------|
| Raphael Runner | `ai-master` | 8090 |
| llama-server (z170n) | `z170n` | 8080 |
| llama-server (agx-orin) | `agx-orin` | 8080 |
| Kokoro TTS | `agx-orin` | 8880 |

### Systemd & Persistence

- **z170n & agx-orin:** System-level `llama-server.service` units, `WantedBy=multi-user.target`, `Restart=always`
- **ai-master:** User-level systemd service under `maynard` with `

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 08:53 PM EST.*
