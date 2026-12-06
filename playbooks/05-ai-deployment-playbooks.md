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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs on the AGX Orin's integrated GPU for image understanding tasks.

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech sidecar running on port `8880`. It uses the Kokoro-82M model with a custom "Great Sage Crystalline DSP" post-processing layer—mathematically fitted pitch lift (1.08×), pre-emphasis, and multi-tap reverb to give the voice a distinct character. Deployed as a FastAPI server in the `/opt/raphael-multimodal` venv.

### GPT-SoVITS (orin-nano)
A high-quality voice cloning TTS engine (v2/v3) running on the Orin Nano's edge GPU. The deployment playbook installs JetPack 6 CUDA 12.6 PyTorch wheels, clones the GPT-SoVITS repo, and manages a dedicated venv at `/opt/gpt-sovits/venv`. A separate fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free unified memory, then trains on verified Great Sage clips from `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It's Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—tasks use `creates:` guards, `update: false` on git clones, and `state: started` with `daemon_reload` to ensure convergence without duplication.

### Ports & Network Bindings

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | 8090 |
| llama-server (Qwen2.5-Coder) | z170n | (configured in playbook) | — |
| llama-server (Qwen4-35B) | agx-orin | `0.0.0.0` | 8080 |
| Kokoro TTS | agx-orin | — | 8880 |
| GPT-SoVITS backend | orin-nano | — | — |

Raphael Runner binds to localhost only, meaning it's accessed via local proxy or SSH tunnel. The AGX Orin's llama-server binds to all interfaces for network-wide access.

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | User (`maynard`) | ai-master | `Restart=always`, `RestartSec=3`, linger enabled |
| `llama-server.service` | System | z170n | `After=network-online.target` |
| `llama-server.service` | System | agx-orin | `After=network-online.target jetson-clocks.service`, `RestartSec=5` |
| `raphael-tts` | System | orin-nano | Stopped during fine-tuning |
| `gpt-sovits-backend` | System | orin-nano | Stopped during fine-tuning |

### Data Flow

1. **User → Raphael Runner** (ai-master): User hits the FastAPI web UI or uses `lab` alias.
2. **Raphael Runner → Inference Nodes**: The runner calls OpenAI-compatible endpoints on z170n and agx-orin for LLM completions.
3. **Inference → Response**: llama-server returns generated text; Raphael persists it to `chat_threads.json`.
4. **TTS Pipeline**: Text output can be routed to Kokoro (AGX Orin, port 8880) or GPT-SoVITS (orin-nano) for voice output.

### Key Design Patterns

- **Hardware-agnostic playbooks**: Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
- **Retired service cleanup**: The ai-master playbook explicitly disables legacy services (`hermes-dashboard`, `skillclaw-proxy`, etc.) to prevent zombie processes.
- **Memory-aware orchestration**: The fine-tuning playbook on orin-nano stops inference services before training, respecting the Orin Nano's constrained unified memory.
- **DSP as code**: The Kokoro TTS server loads fitted DSP parameters from a JSON file (`raphael_dsp.json`), making voice tuning reproducible and version-controlled.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:37 UTC.*
