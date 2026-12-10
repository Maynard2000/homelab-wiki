# Node Migration & Offload Playbooks

This page documents the Ansible playbooks used to migrate services, state, and workloads between nodes in the homelab. These playbooks enforce a core architectural principle: **the control plane (ai-master) stays stateless**, while persistent state and GPU-heavy sidecars live on dedicated edge nodes.

---

## Overview of Migration Playbooks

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
3. **Python venv** — Creates an isolated venv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master's `/tmp/kokoro-stage/`.
5. **DSP config** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch parameters.
6. **STT server** — Writes a FastAPI server (`server.py`) exposing `/health` and `/v1/audio/transcriptions` endpoints.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

Deploys the fast triage router LLM on **orin-nano** using precompiled ARM64 binaries from **agx-orin**.

### Two-Phase Flow

**Phase 1 — Package on agx-orin:**
- Archives `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`
- Fetches the archive to the control plane

**Phase 2 — Deploy on orin-nano:**
- Unarchives ARM64 SM87-optimized `llama-server` binaries
- Downloads `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face
- Installs `raphael-router.service` systemd unit:
  - **Port:** `8085`
  - **Context size:** 8192
  - **GPU layers:** 99 (full offload)
  - **Restart policy:** always, 5s delay
- Enables and starts the service

---

## 3. Voice Model Migration (`migrate-raphael-voice.yml`)

A three-node orchestration that exports a fine-tuned voice and deploys it cluster-wide.

### Phase 1 — Export on thinkpad-p53

- Finds the newest Lightning `.ckpt` checkpoint (excluding `amy-medium-base.ckpt`)
- Exports to ONNX via `piper.train.export_onnx`
- Copies `config.json` alongside as `raphael.onnx.json`
- Fetches both files to `/tmp/raphael-voice/` on the control plane
- Stops and disables legacy `raphael-tts` on thinkpad-p53

### Phase 2 — Deploy on agx-orin

- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`
- Restarts `raphael-tts` service
- Verifies health at `http://localhost:8880/health` (5 retries, 1s delay)

### Phase 3 — Retire on pi4-worker-01

- Stops and disables legacy `raphael-tts` (ignores unreachable)

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the wiki container between nodes.

### Steps

1. **Stop container** on source:
   ```bash
   docker-compose -f /opt/otterwiki/docker-compose.yml down
   ```

2. **Sync data** with rsync (preserves UIDs/GIDs):
   ```bash
   rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/
   ```

3. **Update Ansible inventory** — Change `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with:
   ```bash
   ansible-playbook -i ~/homelab-iac/inventory.ini \
     ~/homelab-iac/playbooks/otterwiki.yml --check --diff
   ```

4. **Verify** — Confirm `http://wiki.home` loads pages and logins correctly, then clean up the old host.

---

## Key Design Principles

- **Stateless control plane** — ai-master never holds persistent state; all data lives on edge nodes (orin-nano, agx-orin).
- **Binary reuse** — The router playbook compiles once on agx-orin (ARM64 SM87) and ships binaries to orin-nano, avoiding redundant builds.
- **Graceful retirement** — Voice migration explicitly stops and disables legacy services on old nodes (thinkpad-p53, pi4-worker-01) with `failed_when: false` to tolerate already-decommissioned hosts.
- **Health verification** — Deployments include post-deploy health checks (TTS health endpoint, wiki login) to confirm success before cleanup.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 09:19 PM EST.*
