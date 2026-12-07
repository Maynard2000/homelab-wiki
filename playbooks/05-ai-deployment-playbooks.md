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

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathemat**ically fitted "Great Sage Crystalline DSP"** profile—pitch lift, pre-emphasis, multi-tap delay gains, and stereo widening—stored in `raphael_dsp.json`. The server lazily loads the Kokoro ONNX model and synthesizes speech on demand, returning WAV audio.

### GPT-SoVITS (orin-nano)
A full TTS engine cloned from the RVC-Boss repository, running in a dedicated Python venv at `/opt/gpt-sovits/venv`. It uses JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0) with force-locked cuDSS and cuSPARSELt runtime libraries to ensure compatibility on the Orin Nano's ARM64 architecture. A companion fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free unified memory, then trains on verified Great Sage voice clips in `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

Every service is deployed via **Ansible playbooks** targeting specific host groups. The playbooks are idempotent—using `creates:` guards, `update: false` on git clones, and `state: started` with `enabled: true` on systemd units—so re-running them converges nodes to the desired state without duplication.

### Systemd Units

| Service | Unit Path | Scope | User | Key Detail |
|---------|-----------|-------|------|------------|
| `raphael.service` | `~maynard/.config/systemd/user/raphael.service` | **User** | maynard | Linger enabled; `Restart=always`, `RestartSec=3` |
| `llama-server.service` (z170n) | `/etc/systemd/system/llama-server.service` | System | ai_user | `After=network-online.target` |
| `llama-server.service` (agx-orin) | `/etc/systemd/system/llama-server.service` | System | maynard | `After=network-online.target jetson-clocks.service` |

The AGX Orin's llama-server depends on `jetson-clocks.service` to ensure the Jetson is in maximum-performance power mode before inference starts.

### Port Map

| Node | Service | Port | Bind Address |
|------|---------|------|--------------|
| ai-master | Raphael Runner | 8090 | 127.0.0.1 (localhost only) |
| z170n | llama-server | (default 8080) | — |
| agx-orin | llama-server (Qwen4) | 8080 | 0.0.0.0 |
| agx-orin | Kokoro TTS | 8880 | — |

### Data Flows

1. **User → ai-master**: The user hits the Raphael Runner web UI on port 8090 (or uses the `lab` shell alias). The runner calls downstream inference endpoints via the OpenAI-compatible API.
2. **ai-master → z170n / agx-orin**: The runner sends chat completions to whichever llama-server is appropriate. The z170n server handles tool-calling workflows via its Jinja template; the AGX Orin handles larger-context or MoE workloads.
3. **ai-master → agx-orin (TTS)**: For voice output, the runner calls the Kokoro sidecar on port 8880, which returns synthesized WAV audio with the fitted DSP profile applied.
4. **orin-nano (fine-tuning)**: The `finetune-gpt-sovits.yml` playbook stops `raphael-tts` and `gpt-sovits-backend` to reclaim the Orin Nano's unified memory, runs training on isolated voice clips, then the services are restarted.

### Hardware-Agnostic Design

Per the lab-runner skill guidelines, playbooks use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades, drive swaps, and node migrations without manual edits. The `hardware_inventory` and `discover_nodes` tools serve as the sole source of truth for live hardware specs.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:10 AM EST.*
