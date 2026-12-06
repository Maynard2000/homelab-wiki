# Node Migration & Offload Playbooks

This page documents the Ansible playbooks used to migrate services, state, and workloads between nodes in the homelab. These playbooks enforce a core architectural principle: **the control plane (ai-master) stays stateless**, while persistent state and GPU-heavy sidecars live on dedicated edge nodes.

---

## Overview of Migration Playbooks

| Playbook | Purpose | Source → Target |
|---|---|---|
| `migrate-tier0-to-orin-nano.yml` | Move STT, TTS, and RAG sidecars off AGX Orin onto Orin Nano | agx-orin → orin-nano |
| `deploy_tier0_router.yml` | Deploy the fast triage router LLM (Qwen2.5-3B) on Orin Nano | agx-orin (build artifacts) → orin-nano |
| `offload-thread-state.yml` | Relocate chat thread/history JSON from ai-master to Orin Nano NVMe | ai-master → orin-nano (NFS mount) |
| `migrate-raphael-voice.yml` | Export fine-tuned ONNX voice model and deploy to TTS services | thinkpad-p53 → agx-orin |
| `migrate-otterwiki.md` | Move OtterWiki container and data to a new node | old host → target node |

---

## 1. Tier-0 Sidecar Migration (`migrate-tier0-to-orin-nano.yml`)

### What It Does

This playbook deploys three Tier-0 services on the Orin Nano and then decommissions them from the AGX Orin:

- **raphael-stt** (port `8001`) — Speech-to-text using faster-whisper (`small.en` model, int8 quantization)
- **raphael-tts** (port `8880`) — Text-to-speech using Kokoro-82M ONNX with custom DSP parameters
- **raphael-rag** (port `8002`) — Retrieval-augmented generation API backed by Qdrant (port `6333`)

### Deployment Steps

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl` via apt.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`), all owned by user `maynard`.
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn[standard]`, `python-multipart`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) from ai-master staging at `/tmp/kokoro-stage/`.
5. **DSP parameters** — Writes `raphael_dsp.json` with fitted pitch lift (1.08), pre-emphasis (0.085), comb-filter taps/gains, and stereo delay (6.8 ms).
6. **STT server** — Deploys a FastAPI server (`server.py`) with a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, Great Sage, SeaweedFS, Qdrant, etc.).
7. **Systemd enable & start** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd services on Orin Nano.
8. **Health verification** — Hits `/health` on all three ports with up to 10 retries (2-second delay) to confirm services are live.
9. **Decommission from AGX Orin** — Stops and disables the same three services on the AGX Orin (`failed_when: false` so it won't break if they were already gone).

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM — **Qwen2.5-3B-Instruct Q4_K_M** — on the Orin Nano at port `8085`. This model acts as a lightweight first-pass classifier that routes incoming requests to the appropriate downstream service.

### Deployment Steps

1. **Package ARM64 binaries** — Archives `/opt/llama.cpp/build/bin` on the AGX Orin (which has precompiled ARM64 SM87 binaries), fetches the tarball to the control plane.
2. **Unarchive on Orin Nano** — Extracts the llama-server binaries into `/opt/llama.cpp/build/`.
3. **Download model** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300-second timeout).
4. **Systemd unit** — Installs `raphael-router.service` running `llama-server` with `--ctx-size 8192 --n-gpu-layers 99` (full GPU offload), bound to `0.0.0.0:8085`. Sets `LD_LIBRARY_PATH` to include CUDA libs.
5. **Enable & start** — Daemon-reloads, enables, and starts the service. A handler restarts it if the unit file changes.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves chat thread and history JSON files off ai-master onto Orin Nano's NVMe via NFS, keeping the control plane stateless.

### Deployment Steps

1. **Install NFS client** — Ensures `nfs-common` is present on ai-master.
2. **Create mount point** — Creates `/mnt/raphael-state` owned by `maynard` (mode `0775`).
3. **Persistent NFS mount** — Mounts `orin-nano:/opt/raphael-state` at `/mnt/raphael-state` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` via `ansible.posix.mount`.
4. **Conditional data migration** — Checks if `chat_threads.json` exists locally on ai-master but *not* remotely on Orin Nano. If so, copies it over (preserving ownership, mode `0664`).
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `lab-runner` directory to enforce statelessness.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from thinkpad-p53 as an ONNX model, deploys it to the AGX Orin's TTS service, and retires legacy TTS instances on other nodes.

### Deployment Steps

1. **Find latest checkpoint** — Searches `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts` for the newest `.ckpt` file (excluding `amy-medium-base.ckpt`). Fails if none found.
2. **Export to ONNX** — Runs `piper.train.export_onnx` to produce `raphael.onnx` in `/opt/raphael-tts/exported/`.
3. **Copy config** — Places `config.json` alongside as `raphael.onnx.json`.
4. **Fetch to control plane** — Pulls both files to `/tmp/raphael-voice/` on ai-master.
5. **Deploy to AGX Orin** — Copies ONNX model and config to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
6. **Retire legacy** — Stops and disables `raphael-tts` on thinkpad-p53 and `pi4-worker-01` (with `ignore_unreachable: true` for the Pi).

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook (not an automated playbook) for moving OtterWiki to a new node:

1. **Stop container** — `docker-compose down` on source.
2. **Rsync data** — `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update inventory** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up old host.

---

## Port & Service Summary

| Service | Port | Node | Systemd Unit |
|---|---|---|---|
| raphael-stt | 8001 | orin-nano | raphael-stt |
| raphael-tts | 8880 | orin-nano (was agx-orin) | raphael-tts |
| raphael-rag | 8002 | orin-nano | raphael-rag |
| Qdrant | 6333 | orin-nano | (managed by raphael-rag) |
| raphael-router | 8085 | orin-nano | raphael-router.service |
| Raphael control plane | 8090 | ai-master | (lab-runner) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 22:53 UTC.*
