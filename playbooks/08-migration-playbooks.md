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
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) from ai-master's `/tmp/kokoro-stage/`.
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted parameters (pitch lift, pre-emphasis, multi-tap reverb gains, stereo delay, MSE loss).
6. **STT server** — Writes a FastAPI server script with a hardcoded homelab vocabulary prompt to improve transcription accuracy for domain-specific terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

A two-play playbook that packages and deploys the fast triage router LLM:

**Play 1 — Package from agx-orin:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 binaries) into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the Ansible control plane

**Play 2 — Deploy on orin-nano:**
- Creates `/opt/llama.cpp/build` and `/opt/models` directories
- Unarchives the precompiled ARM64 llama-server binaries
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face
- Installs `raphael-router.service` systemd unit running on port `8085` with `--ctx-size 8192 --n-gpu-layers 99`
- Enables and starts the service

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

A three-play playbook that exports a fine-tuned TTS voice and deploys it:

**Play 1 — Export on thinkpad-p53:**
- Finds the newest Lightning checkpoint (`.ckpt`), excluding the base model
- Exports it to ONNX format via `piper.train.export_onnx`
- Copies the config alongside as `raphael.onnx.json`
- Fetches both files to ai-master staging at `/tmp/raphael-voice/`
- Stops and disables the legacy `raphael-tts` service on thinkpad-p53

**Play 2 — Deploy on agx-orin:**
- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`
- Restarts `raphael-tts` and verifies health via `http://localhost:8880/health` (retries up to 5 times)

**Play 3 — Retire legacy on worker-01:**
- Stops and disables `raphael-tts` on worker-01 (ignores unreachable nodes)

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container:

1. **Stop** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node
2. **Sync** — `rsync -aHAX --numeric-ids` the `/opt/otterwiki/app-data/` directory to the target, preserving UIDs
3. **Update IaC** — Change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up the old host

---

## Data Flow Summary

```
thinkpad-p53 ──(export ONNX)──→ ai-master ──(fetch)──→ agx-orin
agx-orin ──(archive binaries)──→ ai-master ──(fetch)──→ orin-nano
ai-master ──(stage models)──→ orin-nano (STT/TTS/RAG)
old host ──(rsync)──→ target node (OtterWiki)
```

All Ansible playbooks use `become: true` for privilege escalation, target specific hosts from `inventory.ini`, and follow the pattern of **stage → fetch → deploy → verify**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **STT** | Speech-to-Text | Converts voice input to text for Raphael's voice pipeline |
| **TTS** | Text-to-Speech | Generates Raphael's voice output from text responses |
| **RAG** | Retrieval-Augmented Generation | Lets Raphael query Qdrant for relevant context before answering |
| **ONNX** | Open Neural Network Exchange | Portable model format enabling cross-device inference |
| **DSP** | Digital Signal Processing | Post-processing (pitch, reverb) to shape TTS voice character |
| **GGUF** | GPT-Generated Unified Format | Quantized model format used by llama.cpp for efficient LLM inference |
| **IaC** | Infrastructure as Code | All migrations are codified in Ansible playbooks, not manual steps |
| **MSE** | Mean Squared Error | Loss metric used to fit the DSP parameters to the target voice |
| **KV-cache** | Key-Value Cache | GPU memory cache for transformer attention; `--ctx-size 819

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:32 AM EST.*
