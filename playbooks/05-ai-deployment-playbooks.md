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
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathemat**ically fitted "Great Sage Crystalline DSP"** profile—pitch lift, pre-emphasis, multi-tap reverb, and stereo widening—stored in `raphael_dsp.json`. The server lazily loads the Kokoro model on first request and returns WAV audio.

### GPT-SoVITS (orin-nano)
A voice-cloning TTS engine deployed from the RVC-Boss repository. It runs inside a dedicated Python venv at `/opt/gpt-sovits/venv` with JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0) compiled for aarch64. The playbook installs system audio libraries (ffmpeg, sox, libsox), locks cuDSS/cuSPARSELt runtime versions, and verifies CUDA availability at deploy time. A companion `finetune-gpt-sovits.yml` playbook stops inference services to free the Orin Nano's unified memory, then trains on verified clips in `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Mechanism

Every service is deployed via **Ansible playbooks** targeting specific hosts. The playbooks follow a consistent pattern:

1. **Directory provisioning** — `ansible.builtin.file` creates paths with correct ownership (`maynard:maynard`) and permissions.
2. **Dependency installation** — `apt` for system packages, `pip` for Python venvs, `git` for source clones.
3. **Service unit generation** — `ansible.builtin.copy` writes systemd unit files inline.
4. **Enable & start** — `ansible.builtin.systemd` with `daemon_reload: true`, `enabled: true`, `state: started`.
5. **Handlers** — Restart services only when unit files change (idempotent re-runs).

### Ports & Network Map

| Service | Node | Bind Address | Port | Protocol |
|---------|------|-------------|------|----------|
| Raphael Runner | ai-master | `127.0.0.1` | 8090 | HTTP (FastAPI) |
| llama-server (Qwen2.5-Coder) | z170n | `0.0.0.0` | 8080 | HTTP (OpenAI-compat) |
| llama-server (Qwen4-35B) | agx-orin | `0.0.0.0` | 8080 | HTTP (OpenAI-compat) |
| Kokoro TTS | agx-orin | `0.0.0.0` | 8880 | HTTP (FastAPI) |
| GPT-SoVITS backend | orin-nano | — | — | Internal |

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | User (`maynard`) | ai-master | `Restart=always`, linger enabled, `XDG_RUNTIME_DIR=/run/user/1000` |
| `llama-server.service` | System | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | System | agx-orin | `After=jetson-clocks.service`, `User=maynard`, CUDA PATH/LD_LIBRARY_PATH set |
| `raphael-tts` | System | orin-nano | Stopped during fine-tuning to free memory |
| `gpt-sovits-backend` | System | orin-nano | Stopped during fine-tuning to free memory |

### Data Flow

```
User → ai-master:8090 (Raphael Runner)
         │
         ├─→ z170n:8080 (Qwen2.5-Coder, tool-calling)
         ├─→ agx-orin:8080 (Qwen4-35B, large context)
         ├─→ agx-orin:8880 (Kokoro TTS → WAV)
         └─→ orin-nano (GPT-SoVITS voice cloning)
```

The Raphael Runner on ai-master acts as the orchestrator—it receives user requests and routes them to the appropriate inference backend. Chat history persists to `/mnt/raphael-state/chat_threads.json`. The `lab` and `lab-tool` shell aliases provide CLI access to the runner and tool-generation scripts respectively.

### Hardware-Agnostic Design

Per the project's `SKILLS.md`, playbooks use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades and node migrations without edits. The token-efficient investigation rule mandates `grep_repo` before sequential file reads to stay within context budgets.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 09:03 AM EST.*
