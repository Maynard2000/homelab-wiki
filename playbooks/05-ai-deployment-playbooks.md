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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs alongside the primary Qwen4 server to handle image understanding tasks.

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. Uses the Kokoro-82M model with a custom "Great Sage Crystalline DSP" post-processing layer—mathematically fitted pitch lift (1.08×), pre-emphasis, and multi-tap reverb to give the voice a distinctive character. Model and voice bundle are downloaded from GitHub releases; DSP parameters are stored in `raphael_dsp.json`.

### GPT-SoVITS (orin-nano)
A full TTS engine (v2/v3) deployed from the RVC-Boss repository. Uses JetPack 6 CUDA 12.6 PyTorch wheels compiled for aarch64, with a carefully locked dependency chain (torch 2.8.0, cuDSS, cuSPARSELt) to ensure CUDA availability on the Orin Nano's unified memory. A companion fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free memory, then trains on verified voice clips in `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—tasks use `creates:` guards, `update: false` on git clones, and conditional file checks to avoid redundant work.

### Port Map

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | 127.0.0.1 | 8090 |
| llama-server (Qwen4) | agx-orin | 0.0.0.0 | 8080 |
| Kokoro TTS | agx-orin | 0.0.0.0 | 8880 |
| llama-server (Qwen2.5-Coder) | z170n | 0.0.0.0 | 8080 |

### Systemd Units

| Unit | Scope | Node | Key Detail |
|------|-------|------|------------|
| `raphael.service` | user (linger) | ai-master | `Restart=always`, `RestartSec=3`, env `THREADS_STORE_PATH` |
| `llama-server.service` | system | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | system | agx-orin | `After=network-online.target jetson-clocks.service`, runs as `maynard` |

The AGX Orin's llama-server unit depends on `jetson-clocks.service` to ensure the GPU is clocked before inference starts. The Raphael service uses **systemd linger** (`loginctl enable-linger maynard`) so it starts at boot without requiring a login session.

### Data Flow

1. **User → ai-master**: The user hits the Raphael Runner web UI (or uses the `lab` CLI alias). The runner forwards requests to the appropriate inference endpoint.
2. **ai-master → inference nodes**: The runner calls OpenAI-compatible `/v1/chat/completions` endpoints on z170n or agx-orin depending on the task (code generation vs. large-context reasoning).
3. **TTS pipeline**: Text output can be routed to Kokoro (AGX Orin, low-latency) or GPT-SoVITS (orin-nano, fine-tuned voice clone) for spoken responses.
4. **Fine-tuning (orin-nano)**: The `finetune-gpt-sovits.yml` playbook stops `raphael-tts` and `gpt-sovits-backend` services, freeing the Orin Nano's unified memory for training on isolated voice clips, then restarts services afterward.

### Hardware-Agnostic Design

Per the project's `SKILLS.md`, playbooks use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without manual edits. The `hardware_inventory` and `discover_nodes` tools serve as the sole source of truth for live hardware specs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:43 UTC.*
