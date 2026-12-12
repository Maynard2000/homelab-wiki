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
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch parameters (MSE loss 0.20101).
6. **STT server** — Writes a FastAPI server script with a homelab-specific vocabulary prompt to reduce transcription errors on domain terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

This is a two-play playbook that moves precompiled ARM64 binaries and deploys a fast triage LLM:

### Play 1: Package from agx-orin

- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 llama-server binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the Ansible control plane.

### Play 2: Deploy on orin-nano

- **Directories** — Ensures `/opt/llama.cpp/build` and `/opt/models` exist (owned by `maynard`).
- **Binaries** — Unarchives the precompiled llama-server binaries.
- **Model** — Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/`.
- **Systemd unit** — Installs `raphael-router.service`:
  - Runs `llama-server` with `--ctx-size 8192 --n-gpu-layers 99` on port `8085`.
  - Sets `LD_LIBRARY_PATH` to include CUDA libs.
  - `Restart=always` with 5-second backoff.
- **Enable & start** — Daemon-reloads systemd and starts the service.

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

A three-play playbook that exports a fine-tuned TTS voice and deploys it:

### Play 1: Export on thinkpad-p53

- Finds the newest Lightning `.ckpt` checkpoint (excluding the base `amy-medium-base.ckpt`).
- Exports it to ONNX format via `piper.train.export_onnx` → produces `raphael.onnx`.
- Copies `config.json` alongside as `raphael.onnx.json`.
- Fetches both files to ai-master staging at `/tmp/raphael-voice/`.
- Stops and disables the legacy `raphael-tts` service on thinkpad-p53.

### Play 2: Deploy to agx-orin

- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`.
- Restarts `raphael-tts` on agx-orin.
- Verifies health via `http://localhost:8880/health` (retries up to 5 times).

### Play 3: Retire legacy on worker-01

- Stops and disables `raphael-tts` on worker-01 (with `ignore_unreachable: true` for nodes that may already be decommissioned).

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container between hosts:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source.
2. **Sync data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` (preserves UIDs/GIDs).
3. **Update IaC** — Edit `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `ansible-playbook --check --diff`.
4. **Verify & clean up** — Confirm `http://wiki.home` loads and logins work, then decommission old host.

---

## Data Flow Summary

```
thinkpad-p53 ──(export .ckpt→ONNX)──→ ai-master ──(fetch)──→ agx-orin
agx-orin ──(archive llama.cpp bins)──→ control plane ──(deploy)──→ orin-nano
ai-master ──(stage kokoro models)──→ orin-nano
old host ──(rsync app-data)──→ target node
```

All playbooks run as the `maynard` user with `become: true` for privilege escalation. The control plane never holds persistent state — it only stages artifacts transiently in `/tmp/` before pushing to edge nodes.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | All migrations are codified in Ansible playbooks — no manual SSH-and-hope. |
| **STT** | Speech-to-Text | The `raphael-stt` sidecar transcribes voice input using faster-whisper. |
| **TTS

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:42 PM EST.*
