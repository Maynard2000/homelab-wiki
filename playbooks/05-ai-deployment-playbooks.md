# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks. Each node runs specialized inference workloads—LLM serving, vision-language models, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture spans four machines: **ai-master** (control plane), **z170n** (GPU inference), **agx-orin** (Jetson AGX Orin), and **orin-nano** (edge TTS).

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| **ai-master** | `ai-master.yml` | Raphael Runner (FastAPI web app), Python venv with OpenAI/FastAPI/uvicorn |
| **z170n** | `z170n.yml` | llama-server (GTX 1080 Ti), Qwen2.5-Coder with tool-calling template |
| **agx-orin** | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml`, `deploy-orin-multimodal.yml` | llama-server (Qwen4-35B-A3B), Kokoro-82M TTS, Qwen2.5-VL-7B vision model, raphael-stt |
| **orin-nano** | `deploy-gpt-sovits.yml`, `finetune-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine, raphael-tts, gpt-sovits-backend |

---

## 2. What Each Service Does

### Raphael Runner (ai-master)
The central web interface. A FastAPI app served by uvicorn on `127.0.0.1:8090` that acts as the homelab's AI gateway. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on z170n (GTX 1080 Ti)
An OpenAI-compatible inference server built from the llama.cpp repository. It serves quantized models with full GPU offload (`-ngl 99`). A custom Jinja chat template (`qwen2.5-coder-tools.jinja`) enables tool-calling for Qwen2.5-Coder, injecting function signatures into the system prompt so the model can invoke tools.

### llama-server on AGX Orin (Qwen4-35B-A3B)
A CUDA-accelerated inference server running a 35B-parameter Mixture-of-Experts model quantized to IQ4_XS. Key flags: 32K context, flash attention (`-fa on`), speculative decoding via draft-MTP (`--spec-type draft-mtp`), and CPU offload for token embeddings (`-ot per_layer_token_embd=CPU`). Listens on `0.0.0.0:8080`.

### Qwen2.5-VL-7B (AGX Orin)
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs alongside the Qwen4 LLM on the same Jetson board, enabling image understanding capabilities.

### Kokoro-82M TTS (AGX Orin)
A lightweight text-to-speech sidecar using the Kokoro-82M ONNX model. Deployed as a FastAPI server on port `8880` with a custom "Great Sage Crystalline DSP" layer—mathematically fitted pitch lift (1.08), pre-emphasis, and multi-tap reverb parameters stored in `raphael_dsp.json`. Runs inside the shared `/opt/raphael-multimodal/venv`.

### GPT-SoVITS (orin-nano)
A high-quality voice-cloning TTS engine (v2/v3) running on the Orin Nano edge device. Installed from the RVC-Boss repository with JetPack 6 CUDA 12.6 PyTorch wheels. The fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free unified memory, then trains on verified "Great Sage" voice clips from `/opt/raphael-tts-dataset/`.

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook targets a specific host group and uses `become: true` for root-level operations. Key patterns:

- **Idempotent directory creation** with ownership set to `maynard`
- **Git clones** with `update: false` to avoid overwriting local changes
- **Python venvs** created per-service to isolate dependencies
- **systemd unit files** written inline via `ansible.builtin.copy` with `notify` handlers for restart-on-change

### Ports & Network Topology

| Service | Node | Bind Address | Port | Protocol |
|---------|------|-------------|------|----------|
| Raphael Runner | ai-master | 127.0.0.1 | 8090 | HTTP (FastAPI) |
| llama-server (Qwen2.5-Coder) | z170n | 0.0.0.0 | 8080 | OpenAI-compatible |
| llama-server (Qwen4-35B) | agx-orin | 0.0.0.0 | 8080 | OpenAI-compatible |
| Kokoro TTS | agx-orin | 0.0.0.0 | 8880 | HTTP (FastAPI) |
| GPT-SoVITS Backend | orin-nano | — | — | Internal |

### Systemd Units

| Unit Name | Scope | Node | User | Persistence |
|-----------|-------|------|------|-------------|
| `raphael.service` | user | ai-master | maynard | linger enabled |
| `llama-server.service` | system | z170n | ai_user | multi-user.target |
| `llama-server.service` | system | agx-orin | maynard | multi-user.target |
| `raphael-tts` | system | orin-nano | maynard | multi-user.target |
| `gpt-sovits-backend` | system | orin-nano | maynard | multi-user.target |

The ai-master uses **user-level systemd with linger** (`loginctl enable-linger maynard`) so Raphael persists without an active login. GPU nodes use **system-level units** tied to `multi-user.target` and `network-online.target`.

### Data Flow

1. **User → ai-master**: Shell alias `lab` invokes `runner.py` which calls the Raphael FastAPI app on localhost:8090.
2. **ai-master → GPU nodes**: The runner forwards OpenAI-compatible requests to llama-server endpoints on z170n or agx-orin (port 8080).
3. **TTS pipeline**: Text output can route to Kokoro (agx-orin:8880) or GPT-SoVITS (orin-nano) depending on voice profile.
4. **Fine-tuning**: `finetune-gpt-sovits.yml` stops `raphael-tts` and `gpt-sovits-backend` on orin-nano, trains on `/opt/raphael-tts-dataset/train_sage`, then services restart.

### Key File Paths

| Path | Purpose |
|------|---------|
| `/home/maynard/lab-runner/` | Raphael Runner source + venv |
| `/mnt/raphael-state/chat_threads.json` | Persistent chat history |
| `/opt/llama.cpp/` | llama.cpp build (z170n, agx-orin) |
| `/opt/models/` | GGUF model files |
| `/opt/raphael-multimodal/` | Kokoro TTS + vision model assets |
| `/opt/gpt-sovits/` | GPT-SoVITS repo + venv (orin-nano) |
| `/opt/raphael-tts-dataset/` | Training clips for voice fine-tuning |

### Hardware-Agnostic Design

Per `SKILLS.md`, playbooks use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:39 UTC.*
