# AI & Model Deployment Playbooks

## Overview

The homelab's AI stack is a multi-node, multi-model deployment orchestrated entirely through Ansible playbooks in `~/homelab-iac`. Each node runs specialized inference workloads—LLM serving, text-to-speech, and the Raphael control plane—deployed as systemd services with reproducible configurations. The architecture follows a **right-sized inference** philosophy: everyday queries and tool loops execute at high token rates on dedicated discrete VRAM (`z170n`), while complex planning and multi-file code surgery escalate to a 32B reasoning model (`agx-orin`). All inference runs 100% locally on the LAN and over Tailscale HTTPS.

---

## 1. What Is Installed & Configured

| Node | Playbook(s) | Services Deployed |
|------|-------------|-------------------|
| `ai-master` | `ai-master.yml` | Raphael Runner (FastAPI) |
| `z170n` | `z170n.yml` | llama-server (Qwen2.5-Coder-14B) |
| `agx-orin` | `deploy-agx-llamacpp-qwen4.yml`, `deploy-orin-kokoro.yml` | llama-server (Qwen4-35B-A3B), Kokoro TTS |
| `orin-nano` | `deploy-gpt-sovits.yml` | GPT-SoVITS v2/v3 TTS engine |

---

## 2. What Each Service Does

### Raphael Runner (`ai-master`)

The central web interface and AI gateway. A FastAPI app served by uvicorn on `127.0.0.1:8090` that handles routing, tool registries, and state management—never heavy model weights or vector databases. It stores chat thread history at `/mnt/raphael-state/chat_threads.json` and provides shell aliases (`lab`, `lab-tool`) for quick interaction. Runs as a **user-level** systemd service under `maynard` with linger enabled so it persists across reboots without a login session.

### llama-server on `z170n` (GTX 1080 Ti)

An OpenAI-compatible inference server built from the llama.cpp repository. It serves the **Qwen2.5-Coder-14B-Instruct-Q4_K_M** GGUF model with a 24 576-token context window. The playbook compiles llama.cpp from source targeting CUDA architecture `61` (Pascal), downloads the model from Hugging Face, and exposes it on port `8080` bound to `0.0.0.0`. This is the **fast lane**—high token-rate responses for routine queries and tool-call loops.

### llama-server on `agx-orin` (Jetson AGX Orin)

A second llama.cpp server running the **Qwen4-35B-A3B** model (UD-IQ4_XS quantized, split across two GGUF shards) with a 32 768-token context. Key flags include full GPU offload (`-ngl 99`), flash attention (`-fa on`), quantized KV-cache (`-ctk q8_0 -ctv q8_0`), speculative decoding via MTP draft heads (`--spec-type draft-mtp --spec-draft-n-max 2`), and CPU offload for token embeddings (`-ot per_layer_token_embd=CPU`). Listens on port `8080`. This is the **deep lane**—escalated for complex planning and multi-file code surgery.

### Kokoro TTS on `agx-orin`

A lightweight text-to-speech sidecar using **Kokoro-82M** (ONNX format) served via FastAPI on port `8880`. The playbook installs `kokoro-onnx` and `soundfile` into the `/opt/raphael-multimodal/venv` virtualenv, downloads the model and voice bundle from GitHub, and writes a **Great Sage DSP** parameter file (`raphael_dsp.json`) with mathematically fitted pitch lift, pre-emphasis, multi-tap reverb, and stereo widening. The server script lazy-loads the model on first request and applies DSP post-processing before returning WAV audio.

### GPT-SoVITS on `orin-nano`

A v2/v3 voice-cloning TTS engine cloned from the RVC-Boss repository into `/opt/gpt-sovits`. The playbook installs JetPack 6 CUDA 12.6 PyTorch and Torchaudio wheels (aarch64), locks cuDSS and cuSPARSELt runtime libraries, and verifies CUDA availability. This node handles higher-fidelity voice synthesis tasks that complement the Kokoro sidecar.

---

## 3. How It's Wired Together

### Ports & Endpoints

| Service | Host | Port |
|---------|------|------|
| Raphael Runner | `ai-master` | `8090` |
| llama-server (14B) | `z170n` | `8080` |
| llama-server (35B) | `agx-orin` | `8080` |
| Kokoro TTS | `agx-orin` | `8880` |

### Systemd Units

- **`llama-server.service`** on `agx-orin`: system-level unit, runs as `maynard`, depends on `network-online.target` and `jetson-clocks.service`, restarts on failure with a 5-second delay.
- **`llama-server.service`** on `z170n`: deployed via the `z170n.yml` playbook with the same user and restart semantics.
- **Raphael Runner**: user-level systemd unit with `loginctl enable-linger maynard` so it survives reboots without an active login.

### Data Flow

1. **User request** hits the Raphael Runner on `ai-master:8090`.
2. **Router logic** classifies the request: routine queries go to `z170n:8080` (fast, 14B model); complex planning escalates to `agx-orin:8080` (deep, 35B model).
3. **TTS requests** are dispatched to `agx-orin:8880` (Kokoro) or `orin-nano` (GPT-SoVITS) depending on fidelity requirements.
4. All inter-node traffic stays on the LAN or Tailscale HTTPS—no external API calls.

### Deployment Mechanics

All playbooks live in `~/homelab-iac/playbooks/` and target hosts via `inventory.ini`. Each playbook is idempotent: it checks for existing directories, skips downloads with `creates:` guards, and uses `daemon_reload` before enabling services. Recent commits added a `reset_sandbox` tool (immutable overlayroot reset with boot-timestamp verification), hardened tool-fence stripping with syntax retry, and wired a 180-second background hang-watchdog into task heartbeats.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:01 PM EST.*
