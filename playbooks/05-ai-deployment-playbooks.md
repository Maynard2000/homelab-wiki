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
- **GPU conflict guard:** The playbook explicitly stops and disables `snap.ollama.listener` so it does not compete for GPU VRAM.

### llama-server on agx-orin (Qwen4-35B-A3B)

A second llama.cpp CUDA inference server targeting the Jetson AGX Orin. It serves the **Qwen4-35B-A3B-UD-IQ4_XS** model (split across two GGUF shards) with aggressive optimization flags.

- **Port:** `8080` (bound `0.0.0.0`)
- **Context:** 32 768 tokens
- **KV-cache:** `q8_0` for both K and V (`-ctk q8_0 -ctv q8_0`)
- **Flash attention:** enabled (`-fa on`)
- **Load mode:** `mmap` with lazy loading (`--lazy-mode on`)
- **Offload strategy:** `-ot per_layer_token_embd=CPU` (token embeddings pinned to CPU)
- **Speculative decoding:** draft-MTP with `--spec-draft-n-max 2`
- **GPU layers:** full offload (`-ngl 99`)
- **Metrics & slots:** `--slots --metrics` enabled
- **Systemd unit:** `llama-server.service` (system-level, ordered after `jetson-clocks.service`)

### Kokoro-82M TTS (agx-orin)

A lightweight ONNX-based text-to-speech sidecar running on the same AGX Orin. It uses the **Kokoro-82M** model with a custom "Great Sage Crystalline DSP" post-processing pipeline.

- **Port:** `8880`
- **Model files:** `kokoro-v1.0.onnx`, `voices-v1.0.bin` in `/opt/raphael-multimodal/tts/kokoro/`
- **DSP config:** `raphael_dsp.json` with fitted pitch lift (1.08), pre-emphasis, multi-tap reverb, and stereo widening parameters
- **Server:** FastAPI app at `/opt/raphael-multimodal/tts/server.py` using `kokoro-onnx` and `soundfile`
- **Venv:** `/opt/raphael-multimodal/venv`

### GPT-SoVITS TTS (orin-nano)

A full v2/v3 voice-cloning TTS engine deployed on the Orin Nano edge node.

- **Root:** `/opt/gpt-sovits`
- **Venv:** `/opt/gpt-sovits/venv` (Python 3.10)
- **PyTorch:** JetPack 6 CUDA 12.6 wheels (`torch-2.8.0`, `torchaudio-2.8.0` for `aarch64`)
- **Dependency lock:** Playbook force-locks `nvidia-cudss-cu12<0.6` and `nvidia-cusparselt-cu12` to prevent pip from pulling incompatible CUDA runtime libs
- **Adapter dir:** `/opt/raphael-multimodal/tts` (shared multimodal adapter path)
- **Verification:** Post-install smoke test asserts `torch.cuda.is_available()` and prints version strings

---

## 3. How It Is Deployed & Wired Together

### Deployment Method

All services are deployed via **Ansible playbooks** in the `homelab-iac` repository. Each playbook is idempotent—tasks use `creates:` guards, `state: present`, and conditional downloads to avoid redundant work on re-runs. Systemd units are written inline via `ansible.builtin.copy` with `notify` handlers that trigger `daemon_reload` and restart only on change.

### Port Map

| Service | Host | Port |
|---------|------|------|
| Raphael Runner | `ai-master` | `8090` (localhost) |
| llama-server (Qwen2.5-Coder) | `z170n` | `8080` |
| llama-server (Qwen4-35B) | `agx-orin` | `8080` |
| Kokoro TTS | `agx-orin` | `8880` |

### Data Flow

1. **User → Raphael Runner** (`ai-master:8090`): Chat requests enter via the FastAPI gateway.
2. **Raphael → Inference nodes**: The runner forwards LLM completions to `z170n:8080` or `agx-orin:8080` depending on model routing.
3. **Raphael → TTS**: Speech synthesis requests route to `agx-orin:8880` (Kokoro) or `orin-nano` (GPT-SoVITS) for voice output.
4. **State persistence**: Thread history is written to `/mnt/raphael-state/chat_threads.json` on ai-master.

### Key Systemd Details

- **z170n & agx-orin llama-server**: System-level units (`/etc/systemd/system/llama-server.service`), `WantedBy=multi-user.target`, user `maynard`.
- **agx-orin ordering**:

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 05:13 PM EST.*
