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
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model and voices bundle from ai-master (`/tmp/kokoro-stage/`) to orin-nano's `/opt/raphael-multimodal/tts/kokoro/`.
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted parameters (pitch lift, pre-emphasis, multi-tap reverb gains, stereo delay, MSE loss).
6. **STT server** — Writes a FastAPI server script with the `small.en` Whisper model and a homelab vocabulary prompt to reduce transcription errors on domain-specific terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

A two-play playbook that deploys the **fast triage router LLM** on orin-nano:

### Play 1: Package from agx-orin

- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane (ai-master).

### Play 2: Deploy on orin-nano

- Unarchives the ARM64 `llama-server` binaries into `/opt/llama.cpp/build/`.
- Downloads **Qwen2.5-3B-Instruct Q4_K_M GGUF** model from Hugging Face to `/opt/models/`.
- Installs `raphael-router.service` systemd unit:
  - Runs `llama-server` on port **8085** with `--ctx-size 8192 --n-gpu-layers 99` (full GPU offload).
  - Sets `LD_LIBRARY_PATH` to include CUDA libs.
  - Configured with `Restart=always` / `RestartSec=5` for resilience.
- Enables and starts the service immediately.

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

A three-play playbook that exports a fine-tuned TTS voice and deploys it:

### Play 1: Export on thinkpad-p53

- Finds the newest Lightning `.ckpt` checkpoint (excluding the base `amy-medium-base.ckpt`).
- Exports it to ONNX format via `piper.train.export_onnx` → produces `raphael.onnx`.
- Copies the matching `config.json` as `raphael.onnx.json`.
- Fetches both files to ai-master staging at `/tmp/raphael-voice/`.
- Stops and disables the legacy `raphael-tts` service on thinkpad-p53.

### Play 2: Deploy to agx-orin

- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`.
- Restarts `raphael-tts` service on agx-orin.
- Verifies health via `http://localhost:8880/health` (retries 5× with 1s delay).

### Play 3: Retire legacy on worker-01

- Stops and disables `raphael-tts` on worker-01 (with `ignore_unreachable: true` for resilience).

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container between nodes:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source.
2. **Sync data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/` to target, preserving UIDs/GIDs.
3. **Update IaC** — Edit `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `ansible-playbook --check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work; clean up old host.

---

## How It All Wires Together

```
thinkpad-p53 ──(export ONNX)──→ ai-master ──(fetch+copy)──→ agx-orin
agx-orin ──(archive binaries)──→ ai-master ──(fetch+deploy)──→ orin-nano
ai-master ──(stage models)──→ orin-nano (STT/TTS/RAG sidecars)
```

All playbooks use `become: true` for root access, target nodes by inventory hostname, and follow the pattern: **stage on control plane → fetch → deploy to target → verify health**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts voice input to text for Raphael's conversational pipeline |
| **TTS** | Text-to-Text | Converts LLM responses to natural speech output |
| **RAG** | Retrieval-Augmented Generation | Gives the LLM access to homelab documentation via vector search |
| **LLM** | Large Language Model | The core AI model powering reasoning and responses |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by llama.cpp for efficient inference |
| **ONNX** | Open

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:29 AM EST.*
