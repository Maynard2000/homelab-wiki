# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks. Each node runs specialized inference workloads—LLM serving, vision-language models, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture spans four machines: **ai-master** (control plane), **z170n** (GPU inference), **agx-orin** (Jetson AGX Orin), and **orin-nano** (edge TTS).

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
- **Chat template:** custom Jinja file (`qwen2.5-coder-tools.jinja`)
- **Alias:** `qwen2.5-coder-14b`
- **Parallelism:** 1 slot (`--parallel 1`)

The playbook also **stops and disables** `snap.ollama.listener` to prevent it from competing for GPU VRAM.

### llama-server on agx-orin (Qwen4-35B-A3B)

A second llama.cpp CUDA inference server targeting the Jetson AGX Orin's unified memory. It serves the **Qwen4-35B-A3B-UD-IQ4_XS** model (split across two GGUF shards).

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 32 768 tokens
- **KV-cache:** `q8_0` for K and V
- **Flash attention:** enabled (`-fa on`)
- **Speculative decoding:** draft-MTP with 2 draft tokens (`--spec-type draft-mtp --spec-draft-n-max 2`)
- **Offload strategy:** token embeddings pinned to CPU (`-ot per_layer_token_embd=CPU`)
- **Load mode:** `mmap` with lazy loading (`--lazy-mode on`)
- **Metrics & slots:** both enabled for observability

### Kokoro-82M TTS (agx-orin)

A lightweight text-to-speech sidecar running Kokoro-82M via ONNX Runtime inside the `/opt/raphael-multimodal` venv. It applies a **fitted "Great Sage" DSP** post-processing chain (pitch lift, pre-emphasis, multi-tap reverb, stereo widening) with parameters stored in `raphael_dsp.json`.

- **Port:** `8880`
- **Model files:** `kokoro-v1.0.onnx`, `voices-v1.0.bin`
- **DSP config:** `/opt/raphael-multimodal/tts/kokoro/raphael_dsp.json`
- **Server script:** `/opt/raphael-multimodal/tts/server.py` (FastAPI)

### GPT-SoVITS v2/v3 TTS (orin-nano)

A full voice-cloning TTS engine deployed from the RVC-Boss/GPT-SoVITS repository. The playbook installs JetPack 6 CUDA 12.6 PyTorch 2.8.0 wheels (aarch64), locks cuDSS/cuSPARSELt runtime libs, and creates a dedicated venv at `/opt/gpt-sovits/venv`.

- **Root:** `/opt/gpt-sovits`
- **Adapter dir:** `/opt/raphael-multimodal/tts`
- **CUDA stack:** CUDA 12.6, cuDNN 9, PyTorch 2.8.0 (JP6 wheels)

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are provisioned via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—verified with `--check --diff` before apply—and uses `become: true` for system-level tasks.

### Systemd Units

| Service | Unit Name | User | Restart Policy |
|---------|-----------|------|----------------|
| z170n llama-server | `llama-server.service` | `maynard` | `always` (5 s) |
| agx-orin llama-server | `llama-server.service` | `maynard` | `always` (5 s) |
| Raphael Runner | user-level unit | `maynard` | linger enabled |

### Data Flow

1. **User → ai-master** — Chat requests hit the Raphael Runner on `127.0.0.1:8090`.
2. **ai-master → z170n / agx-orin** — The Runner forwards inference requests to the appropriate llama-server endpoint (`:8080`) depending on model routing.
3. **ai-master → agx-orin Kokoro** — TTS requests route to the Kokoro sidecar on `:8880` for voice output.
4. **ai-master → orin-nano** — GPT-SoVITS handles voice-cloning TTS tasks via its adapter interface.

### Key Paths

- **z170n models:** `/home/maynard/ai-stack/models/`
- **z170n llama.cpp:** `/home/maynard/ai-stack/llama.cpp`
- **agx-orin llama.cpp:** `/opt/llama.cpp`
- **agx-orin models:** `/opt/models/`
- **agx-orin multimodal:** `/opt/raphael-multimodal/`
- **orin-nano GPT-SoVITS:** `/opt/gpt-sovits/`

### Recent Orchestrator Changes

The latest commit (`350d283`) adds a **4-zone KV cache architecture**, thread lifecycle management, and a context-aware `create_tool` gate to the orchestrator. The harness now caps consecutive tool parse/lint errors at **2 retries** before escalating.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:01 AM EST.*
