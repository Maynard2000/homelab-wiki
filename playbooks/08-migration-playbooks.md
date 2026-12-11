# Node Migration & Offload Playbooks

This page documents the Ansible playbooks used to migrate services, state, and workloads between nodes in the homelab. These playbooks enforce a core architectural principle: **the control plane (ai-master) stays stateless**, while persistent state and GPU-heavy sidecars live on dedicated edge nodes. All deployments are driven exclusively through Ansible playbooks in `homelab-iac`, verified with `--check --diff` before any apply.

---

## Playbook Overview

| Playbook | Purpose | Source → Target |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploy STT, TTS, and RAG sidecars | ai-master staging → orin-nano |
| `deploy_tier0_router.yml` | Deploy fast triage router LLM | agx-orin → orin-nano |
| `migrate-raphael-voice.yml` | Export & deploy fine-tuned voice | thinkpad-p53 → agx-orin |
| `migrate-otterwiki.md` | Move OtterWiki container + data | old host → target node |

---

## 1. Tier-0 Sidecar Migration (`migrate-tier0-to-orin-nano.yml`)

Deploys three Tier-0 services on **orin-nano**:

- **raphael-stt** (port `8001`) — Speech-to-text via faster-whisper (`small.en`, int8) with a homelab vocabulary prompt for domain terms (Raphael, SeaweedFS, Orin Nano, AGX Orin, etc.)
- **raphael-tts** (port `8880`) — Text-to-speech using Kokoro-82M ONNX with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb at 8/15.5/24 ms)
- **raphael-rag** (port `8002`) — Retrieval-augmented generation API backed by Qdrant (port `6333`)

### Deployment Steps

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`).
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master's `/tmp/kokoro-stage/`.
5. **DSP parameters** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch parameters (MSE loss 0.20101).
6. **STT server** — Writes a FastAPI server script with a homelab vocabulary prompt to bias Whisper transcription toward domain-specific terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

This is a two-play playbook that moves precompiled ARM64 binaries and deploys a fast triage LLM:

### Play 1: Package from agx-orin

- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 llama-server binaries) on **agx-orin**
- Fetches the tarball to the Ansible control plane at `/tmp/llama-bin-orin.tar.gz`

### Play 2: Deploy on orin-nano

- Unarchives the binaries into `/opt/llama.cpp/build/`
- Downloads **Qwen2.5-3B-Instruct Q4_K_M** GGUF model from Hugging Face to `/opt/models/`
- Installs `raphael-router.service` as a systemd unit:
  - Runs `llama-server` on port `8085` with `--ctx-size 8192 --n-gpu-layers 99` (full GPU offload)
  - Sets `LD_LIBRARY_PATH` for CUDA and llama.cpp shared libs
  - Configured with `Restart=always` / `RestartSec=5` for resilience
- Enables and starts the service immediately

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

A three-play playbook that exports a fine-tuned TTS voice and deploys it across the cluster:

### Play 1: Export on thinkpad-p53

- Finds the newest Lightning checkpoint (`.ckpt`), excluding the base `amy-medium-base.ckpt`
- Exports it to ONNX format via `piper.train.export_onnx` → produces `raphael.onnx`
- Copies the matching `config.json` as `raphael.onnx.json`
- Fetches both files to ai-master staging at `/tmp/raphael-voice/`
- Stops and disables the legacy `raphael-tts` service on thinkpad-p53

### Play 2: Deploy to agx-orin

- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`
- Restarts `raphael-tts` service
- Verifies health via `http://localhost:8880/health` (retries up to 5 times)

### Play 3: Retire legacy on worker-01

- Stops and disables `raphael-tts` on **worker-01** (with `ignore_unreachable: true` for resilience)

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container between nodes:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source
2. **Sync data** — `rsync -aHAX --numeric-ids` to preserve container UIDs/GIDs
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff`
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up old host

---

## Data Flow Summary

```
thinkpad-p53 ──(export ONNX)──→ ai-master ──(fetch)──→ agx-orin
agx-orin ──(archive binaries)──→ control plane ──(deploy)──→ orin-nano
ai-master ──(stage models)──→ orin-nano (STT/TTS/RAG)
old host ──(rsync)──→ target node (OtterWiki)
```

All playbooks run as the `maynard` user, use `become: true` for privilege escalation, and follow the pattern: **stage on control plane → deploy to edge node → verify health → retire legacy**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts voice input to text for Raphael's conversational pipeline |
| **TTS** | Text-to-Text | Converts LLM responses back to natural speech output |
| **RAG** | Retrieval-Augmented Generation | Lets Raphael query Qdrant for relevant context before answering |
| **ONNX** | Open Neural Network Exchange | Portable model format allowing inference across ARM64/x86 without retraining |
| **GGUF** | GPT-Generated Unified Format | Quantized model format for llama.cpp; Q4_K_M balances size vs quality |
| **DSP** | Digital Signal Processing | Post-processing

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:45 AM EST.*
