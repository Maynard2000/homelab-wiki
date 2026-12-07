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
A lightweight ONNX-based text-to-speech sidecar served via FastAPI on port `8880`. It applies a mathemat**ically fitted DSP profile** (`raphael_dsp.json`) that adds pitch lift (1.08×), pre-emphasis filtering, and a three-tap reverb convolution to give the synthesized voice a distinctive "crystalline" character. The model files (`kokoro-v1.0.onnx`, `voices-v1.0.bin`) are downloaded from GitHub releases and cached locally.

### GPT-SoVITS (orin-nano)
A full TTS engine cloned from the RVC-Boss repository and installed into `/opt/gpt-sovits` with a dedicated Python venv. The playbook installs JetPack 6 CUDA 12.6 PyTorch and Torchaudio wheels from a custom release, strips conflicting torch entries from `requirements.txt`, and force-locks compatible cuDSS/cuSPARSELt runtime libraries. A companion fine-tuning playbook (`finetune-gpt-sovits.yml`) stops inference services to free the Orin Nano's unified memory, then trains on verified clips in `/opt/raphael-tts-dataset/train_sage`.

---

## 3. How It Is Deployed & Wired Together

### Deployment Mechanism

Every service is deployed via **Ansible playbooks** targeting specific hosts. The playbooks are idempotent—they use `creates:` guards, `update: false` on git clones, and conditional file checks to avoid redundant work on re-runs.

### Systemd Units

| Service | Unit Path | Scope | User | Port |
|---------|-----------|-------|------|------|
| raphael.service | `~maynard/.config/systemd/user/raphael.service` | user | maynard | 8090 (localhost) |
| llama-server (z170n) | `/etc/systemd/system/llama-server.service` | system | ai_user | (default) |
| llama-server (agx-orin) | `/etc/systemd/system/llama-server.service` | system | maynard | 8080 |
| Kokoro TTS | (FastAPI via multimodal venv) | system | maynard | 8880 |

All system-level units use `Restart=always` with a 3–5 second restart delay. The Raphael user service relies on `loginctl enable-linger maynard` to survive reboots without an active login session.

### Data Flow

```
User → ai-master:8090 (Raphael Runner)
         ↓ (OpenAI-compatible API calls)
         ├── z170n:llama-server (Qwen2.5-Coder, tool-calling)
         └── agx-orin:8080 (Qwen4-35B-A3B, large context)
         ↓ (TTS requests)
         ├── agx-orin:8880 (Kokoro-82M, lightweight)
         └── orin-nano (GPT-SoVITS, fine-tuned voice)
```

### Key Design Patterns

- **Hardware-agnostic playbooks:** Use `ansible_facts` (`ansible_default_ipv4.interface`, `ansible_memtotal_mb`), filesystem UUIDs, and capability checks (`command -v nvidia-smi`) so playbooks survive hardware upgrades without edits.
- **Retired service cleanup:** The ai-master playbook explicitly disables legacy services (`hermes-dashboard`, `skillclaw-proxy`, etc.) to prevent port conflicts.
- **Memory-aware orchestration:** The fine-tuning playbook on orin-nano stops `raphael-tts` and `gpt-sovits-backend` before training, then the services are restarted afterward—critical on a unified-memory edge device.
- **Dependency locking:** GPT-SoVITS strips torch/torchaudio from upstream requirements and force-reinstalls JetPack 6 wheels, then validates with `torch.cuda.is_available()` to confirm GPU access before marking the install complete.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:37 AM EST.*
