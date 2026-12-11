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
5. **DSP parameters** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch-lift coefficients (MSE loss 0.20101).
6. **STT server** — Writes a FastAPI server script with the homelab vocabulary prompt baked in for accurate transcription of domain-specific terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

This is a two-play playbook that moves precompiled ARM64 binaries and deploys a fast triage LLM:

### Play 1 — Package on agx-orin

- Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the Ansible control plane (ai-master)

### Play 2 — Deploy on orin-nano

- Creates `/opt/llama.cpp/build` and `/opt/models` directories
- Unarchives the precompiled ARM64 SM87 llama-server binaries
- Downloads **Qwen2.5-3B-Instruct Q4_K_M** GGUF model from Hugging Face
- Installs `raphael-router.service` systemd unit:
  - **Model**: Qwen2.5-3B-Instruct-Q4_K_M.gguf
  - **Port**: `8085`
  - **Context size**: 8192 tokens
  - **GPU layers**: 99 (full offload)
  - **Restart policy**: always, 5-second delay
- Enables and starts the service

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

A three-play playbook that exports a fine-tuned TTS voice and deploys it across nodes:

### Play 1 — Export on thinkpad-p53

- Finds the newest Lightning `.ckpt` checkpoint (excluding base model)
- Exports it to ONNX format via `piper.train.export_onnx`
- Copies `config.json` alongside as `raphael.onnx.json`
- Fetches both artifacts to ai-master staging at `/tmp/raphael-voice/`
- Stops and disables legacy `raphael-tts` on thinkpad-p53

### Play 2 — Deploy on agx-orin

- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`
- Restarts `raphael-tts` service
- Verifies health at `http://localhost:8880/health` (retries 5×, 1s delay)

### Play 3 — Retire on worker-01

- Stops and disables legacy `raphael-tts` on worker-01 (ignores unreachable)

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container between hosts:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source
2. **Sync data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/`
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff`
4. **Verify** — Confirm `http://wiki.home` loads and logins work; clean up old host

---

## Data Flow Summary

```
thinkpad-p53 ──(export ONNX)──→ ai-master ──(copy)──→ agx-orin
agx-orin ──(archive binaries)──→ ai-master ──(unarchive)──→ orin-nano
ai-master ──(stage Kokoro models)──→ orin-nano
old host ──(rsync app-data)──→ target node
```

All paths flow through ai-master as the stateless control plane. Edge nodes hold persistent state and GPU workloads.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts voice input to text for Raphael's conversational pipeline |
| **TTS** | Text-to-Speech | Generates Raphael's voice output from text responses |
| **RAG** | Retrieval-Augmented Generation | Lets Raphael query Qdrant for relevant context before answering |
| **ONNX** | Open Neural Network Exchange | Portable model format enabling inference across ARM64/x86 hardware |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by llama.cpp for efficient LLM inference |
| **DSP** | Digital Signal Processing | Post-processing (pitch, reverb) applied to TTS output for voice quality |
| **MSE** | Mean Squared Error | Loss metric used to fit DSP parameters to the target voice |
| **IaC** | Infrastructure as Code | All migrations are Ansible play

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:17 PM EST.*
