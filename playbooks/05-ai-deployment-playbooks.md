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
A vision-language model served via llama.cpp with a multimodal projection file (`mmproj-F16.gguf`). Runs on the AGX Orin's unified memory, enabling image understanding alongside text inference.

### Kokoro-82M TTS (AGX Orin)
A lightweight ONNX-based text-to-speech engine running on port `8880`. It applies a mathematically fitted "Great Sage Crystalline DSP" post-processing chain—pitch lift, pre-emphasis, multi-tap delay with specific gains, and stereo widening—defined in `raphael_dsp.json`. The server is a FastAPI sidecar at `/opt/raphael-multimodal/tts/server.py`.

### GPT-SoVITS (orin-nano)
A v2/v3 voice-cloning TTS engine deployed from the RVC-Boss repository. It uses JetPack 6 CUDA 12.6 PyTorch wheels (torch 2.8.0, torchaudio 2.8.0) with force-locked cuDSS and cuSPARSELt runtime libraries. A fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free the Orin Nano's unified memory, then trains on verified Great Sage voice clips in `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—using `creates:` guards, `update: false` on git clones, and conditional file checks—so re-runs don't duplicate work or break state.

### Ports & Network Bindings

| Service | Node | Bind Address | Port |
|---------|------|-------------|------|
| Raphael Runner | ai-master | `127.0.0.1` | 8090 |
| llama-server (Qwen4) | agx-orin | `0.0.0.0` | 8080 |
| Kokoro TTS | agx-orin | `0.0.0.0` | 8880 |
| llama-server (Qwen2.5-Coder) | z170n | (default) | 8080 |

### Systemd Units

| Unit | Scope | Node | Key Details |
|------|-------|------|-------------|
| `raphael.service` | User (`maynard`) | ai-master | `Restart=always`, linger enabled, `WantedBy=default.target` |
| `llama-server.service` | System | z170n | `After=network-online.target`, runs as `ai_user` |
| `llama-server.service` | System | agx-orin | `After=network-online.target jetson-clocks.service`, runs as `maynard` |

The AGX Orin's llama-server unit depends on `jetson-clocks.service` to ensure GPU clocks are set before inference begins. The Raphael service uses `XDG_RUNTIME_DIR=/run/user/1000` for proper user-scope systemd communication.

### Data Flow

1. **User → ai-master**: The user hits the Raphael Runner web UI (port 8090) or uses the `lab` CLI alias.
2. **ai-master → inference nodes**: The Runner forwards requests to the appropriate backend—z170n for code generation, agx-orin for large-context reasoning or vision tasks.
3. **TTS pipeline**: Text output can be routed to Kokoro (AGX Orin, port 8880) for real-time speech or GPT-SoVITS (orin-nano) for voice-cloned speech.
4. **State persistence**: Chat threads are stored as JSON at `/mnt/raphael-state/chat_threads.json` on ai-master, surviving service restarts.

### Key Design Patterns

- **Hardware-agnostic playbooks**: Per the project's `SKILLS.md`, playbooks use `ansible_facts` (e.g., `ansible_default_ipv4.interface`, `ansible_memtotal_mb`) and capability checks (`command -v nvidia-smi`) so they survive hardware upgrades without edits.
- **Retired service cleanup**: The ai-master playbook explicitly disables legacy services (`hermes-dashboard`, `skillclaw-proxy`, etc.) to prevent zombie processes.
- **Memory-aware orchestration**: The GPT-SoVITS fine-tuning playbook stops `raphael-tts` and `gpt-sovits-backend` before training, then expects them to be restarted—acknowledging the Orin Nano's constrained unified memory.
- **Dependency locking**: The GPT-SoVITS deployment force-reinstalls JetPack 6 torch/torchaudio wheels after installing requirements, preventing pip from pulling incompatible x86 or newer CUDA builds.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 00:35 UTC.*
