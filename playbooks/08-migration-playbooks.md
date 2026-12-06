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
6. **STT server** — Deploys a FastAPI server (`server.py`) with a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, Proxmox, etc.).
7. **Systemd activation** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd services with `daemon_reload: true`.
8. **Health verification** — Polls `/health` on each service port (8001, 8880, 8002) with up to 10 retries at 2-second intervals.
9. **Decommission from AGX Orin** — Stops and disables the same three services on `agx-orin` (with `failed_when: false` to tolerate already-absent units).

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM using **Qwen2.5-3B-Instruct** (Q4_K_M GGUF quantization) on the Orin Nano. This model handles quick intent classification before routing requests to larger models.

### Deployment Steps

1. **Artifact packaging on AGX Orin** — Archives the precompiled ARM64 SM87 `llama-server` binaries from `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches the archive to the control plane.
2. **Unarchive on Orin Nano** — Extracts binaries to `/opt/llama.cpp/build/` owned by `maynard`.
3. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/` (300-second timeout).
4. **Systemd unit** — Writes `/etc/systemd/system/raphael-router.service` configured to run `llama-server` with `--ctx-size 8192 --n-gpu-layers 99` on port `8085`, with `Restart=always` and `RestartSec=5`.
5. **Enable and start** — Activates the service with a handler that restarts on unit file change.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Relocates chat thread and history JSON files from ai-master's local disk to Orin Nano's NVMe via NFS, keeping the control plane stateless.

### Key Variables

| Variable | Value |
|---|---|
| `ctrl_user` | `maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `mount_point` | `/mnt/raphael-state` |
| `remote_export` | `orin-nano:/opt/raphael-state` |
| `threads_file` | `/mnt/raphael-state/chat_threads.json` |

### Deployment Steps

1. **Install NFS client** — Ensures `nfs-common` is present on ai-master.
2. **Mount directory** — Creates `/mnt/raphael-state` owned by `maynard` with mode `0775`.
3. **Persistent NFS mount** — Configures `/etc/fstab` via `ansible.posix.mount` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3`.
4. **Conditional data migration** — Checks if `chat_threads.json` exists locally on ai-master but not yet on the remote NVMe. If so, copies it over with `remote_src: true` (mode `0664`).
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `runner_dir` to enforce statelessness.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from `thinkpad-p53` as an ONNX model, deploys it to `agx-orin`, and retires legacy TTS services on both `thinkpad-p53` and `pi4-worker-01`.

### Deployment Steps

1. **Find latest checkpoint** — Searches `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts` for the newest `.ckpt` file (excluding `amy-medium-base.ckpt`). Fails if none found.
2. **Export to ONNX** — Runs `piper.train.export_onnx` with the selected checkpoint, outputting `raphael.onnx` to `/opt/raphael-tts/exported/`.
3. **Copy config** — Places `config.json` alongside as `raphael.onnx.json`.
4. **Fetch to control plane** — Pulls both files to `/tmp/raphael-voice/` on ai-master.
5. **Deploy to AGX Orin** — Copies ONNX model and config to `/opt/raphael-multimodal/tts/voices/`, then restarts `raphael-tts` and verifies health at `http://localhost:8880/health`.
6. **Retire legacy services** — Stops and disables `raphael-tts` on `thinkpad-p53` and `pi4-worker-01` (with `ignore_unreachable: true` for the Pi).

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container:

1. **Stop container** — `docker-compose down` on source.
2. **Sync data** — `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads correctly, then clean up old host.

---

## Port & Service Summary

| Service | Port | Node | Systemd Unit |
|---|---|---|---|
| raphael-stt | 8001 | orin-nano | raphael-stt.service |
| raphael-tts | 8880 | orin-nano (migrated from agx-orin) | raphael-tts.service |
| raphael-rag | 8002 | orin-nano | raphael-rag.service |
| Qdrant | 6333 | orin-nano | (co-located with raphael-rag) |
| raphael-router | 8085 | orin-nano | raphael-router.service |
| Raphael control plane | 8090 | ai-master | (lab-runner) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 18:59 UTC.*
