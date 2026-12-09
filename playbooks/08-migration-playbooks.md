# Node Migration & Offload Playbooks

This page documents the Ansible playbooks used to migrate services, state, and workloads between nodes in the homelab. These playbooks enforce a core architectural principle: **the control plane (ai-master) stays stateless**, while persistent state and GPU-heavy sidecars live on dedicated edge nodes.

---

## Overview of Migration Playbooks

| Playbook | Purpose | Source → Target |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | Deploy STT, TTS, and RAG sidecars on Orin Nano | ai-master staging → orin-nano |
| `deploy_tier0_router.yml` | Deploy fast triage router LLM (Qwen2.5-3B) | agx-orin (build artifacts) → orin-nano |
| `migrate-raphael-voice.yml` | Export fine-tuned ONNX voice model and deploy to TTS | thinkpad-p53 → agx-orin |
| `migrate-otterwiki.md` | Move OtterWiki container and data to a new node | old host → target node |

---

## 1. Tier-0 Sidecar Migration (`migrate-tier0-to-orin-nano.yml`)

### What It Does

This playbook deploys three Tier-0 services on the Orin Nano:

- **raphael-stt** (port `8001`) — Speech-to-text using faster-whisper (`small.en` model, int8 quantization) with a homelab vocabulary prompt for domain-specific terms (Raphael, SeaweedFS, Orin Nano, AGX Orin, etc.)
- **raphael-tts** (port `8880`) — Text-to-speech using Kokoro-82M ONNX with custom DSP parameters (pitch lift 1.08, pre-emphasis 0.085, multi-tap reverb at 8/15.5/24 ms)
- **raphael-rag** (port `8002`) — Retrieval-augmented generation API backed by Qdrant (port `6333`)

### Deployment Steps

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/` and `cache/`).
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voices bundle (`voices-v1.0.bin`) from ai-master's `/tmp/kokoro-stage/`.
5. **DSP configuration** — Writes `raphael_dsp.json` with mathematically fitted reverb and pitch parameters (MSE loss 0.20101).
6. **STT server** — Writes a FastAPI server script with the homelab vocabulary prompt baked in for accurate transcription of domain-specific terms.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM (Qwen2.5-3B-Instruct, Q4_K_M quantization) on the Orin Nano at port `8085`. This model handles quick intent classification and routing decisions before heavier models are invoked.

### Deployment Steps

1. **Build artifact transfer** — Archives `/opt/llama.cpp/build/bin` on `agx-orin` (precompiled ARM64 SM87 binaries), fetches the tarball to the control plane, then unarchives it on `orin-nano` at `/opt/llama.cpp/build/`.
2. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/` on orin-nano.
3. **Systemd unit** — Installs `raphael-router.service` running `llama-server` with `--ctx-size 8192 --n-gpu-layers 99` (full GPU offload), bound to `0.0.0.0:8085`.
4. **Service activation** — Enables and starts the unit with `Restart=always` and a 5-second restart delay.

---

## 3. Raphael Voice Migration (`migrate-raphael-voice.yml`)

### What It Does

A three-phase playbook that exports a fine-tuned ONNX voice model from the training node and deploys it to the production TTS service.

### Phase Breakdown

| Phase | Host | Action |
|---|---|---|
| Export | `thinkpad-p53` | Find latest `.ckpt`, export to `raphael.onnx` |
| Deploy | `agx-orin` | Copy ONNX + config, restart TTS, verify health |
| Cleanup | `pi4-worker-01` | Stop and disable legacy TTS service |

### Key Details

- The export step searches `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts` for the newest checkpoint (excluding `amy-medium-base.ckpt`).
- Artifacts are fetched to ai-master at `/tmp/raphael-voice/` as a staging relay.
- On `agx-orin`, files land in `/opt/raphael-multimodal/tts/voices/` and the `raphael-tts` service is restarted.
- Health verification polls `http://localhost:8880/health` with up to 5 retries.

---

## 4. OtterWiki Migration (`migrate-otterwiki.md`)

### What It Does

A runbook (not a fully automated playbook) for moving the OtterWiki container to a new node.

### Steps

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on the source node.
2. **Sync data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target-node:/opt/otterwiki/app-data/` preserving UIDs and permissions.
3. **Update Ansible inventory** — Edit `hosts:` in `~/homelab-iac/playbooks/otterwiki.yml` and the upstream IP in `~/homelab-iac/playbooks/pihole.yml`. Verify with `--check --diff`.
4. **Verify and clean up** — Confirm `http://wiki.home` loads correctly, then decommission the old host.

---

## Data Flow Summary

```
thinkpad-p53 ──(export ONNX)──▶ ai-master ──(relay)──▶ agx-orin (TTS prod)
agx-orin ──(llama.cpp binaries)──▶ ai-master ──(relay)──▶ orin-nano (router)
ai-master ──(kokoro stage)──▶ orin-nano (TTS + STT + RAG)
old host ──(rsync)──▶ new node (OtterWiki)
```

All migrations follow the same pattern: **build/train on a capable node → stage on ai-master → deploy to the target edge node → verify health → retire legacy services**.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:19 AM EST.*
