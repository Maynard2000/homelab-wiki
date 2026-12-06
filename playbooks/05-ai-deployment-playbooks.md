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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs on the AGX Orin's unified memory, enabling image understanding alongside text generation.

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech engine running on port `8880`. It applies a mathematically fitted "Great Sage Crystalline DSP" profile—pitch lift, pre-emphasis, and multi-tap reverb—stored in `raphael_dsp.json`. The server is a FastAPI sidecar at `/opt/raphael-multimodal/tts/server.py` using the `kokoro-onnx` library.

### GPT-SoVITS (orin-nano)
A v2/v3 voice-cloning TTS engine deployed from the RVC-Boss repository. It runs in a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels. The fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free the Orin Nano's unified memory for training on the Great Sage voice dataset.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook targets a specific host group and uses `become: true` for root-level operations. Key patterns:

- **Idempotent directory creation** with `ansible.builtin.file` (state: directory)
- **Git clones** with `update: false` to avoid overwriting local changes
- **Systemd unit files** written via `ansible.builtin.copy` with inline content
- **Handlers** to restart services only when unit files change
- **Shell aliases** injected into `.bashrc` via `ansible.builtin.blockinfile`

### Ports & Network Topology

| Service | Node | Bind Address | Port | Protocol |
|---------|------|-------------|------|----------|
| Raphael Runner | ai-master | 127.0.0.1 | 8090 | HTTP (FastAPI) |
| llama-server (Qwen2.5-Coder) | z170n | 0.0.0.0 | 8080 | OpenAI-compatible |
| llama-server (Qwen4-35B) | agx-orin | 0.0.0.0 | 8080 | OpenAI-compatible |
| Kokoro TTS | agx-orin | 0.0.0.0 | 8880 | HTTP (FastAPI) |
| GPT-SoVITS | orin-nano | 0.0.0.0 | varies | HTTP |

### Systemd Units

| Unit Name | Scope | Node | User | Persistence |
|-----------|-------|------|------|-------------|
| `raphael.service` | user | ai-master | maynard | linger enabled |
| `llama-server.service` | system | z170n | root (ai_user) | multi-user.target |
| `llama-server.service` | system | agx-orin | maynard | multi-user.target |
| `raphael-tts` | system | orin-nano | maynard | multi-user.target |
| `gpt-sovits-backend` | system | orin-nano | maynard | multi-user.target |

### Data Flow

1. **User → ai-master**: The `lab` alias or web UI on port 8090 sends prompts to Raphael Runner.
2. **ai-master → inference nodes**: Raphael Runner routes requests to the appropriate llama-server endpoint (z170n or agx-orin) via OpenAI-compatible API calls.
3. **Inference → response**: Models generate completions; tool-calling templates on z170n allow structured function invocations.
4. **TTS pipeline**: Text responses can be routed to Kokoro (agx-orin:8880) or GPT-SoVITS (orin-nano) for voice output.

### Hardware-Agnostic Design

Per the `SKILLS.md` conventions, playbooks use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits. The token-efficient investigation rule mandates `grep_repo` before reading whole files to stay within context budgets.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 12:50 UTC.*
