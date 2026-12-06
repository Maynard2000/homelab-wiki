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
6. **STT server** — Deploys a FastAPI server (`server.py`) with a homelab vocabulary prompt for Whisper, exposing `/health` and `/v1/audio/transcriptions` endpoints.
7. **Systemd activation** — Enables and starts all three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) with `daemon_reload: true`.
8. **Health verification** — Polls `http://localhost:{port}/health` on each service with up to 10 retries at 2-second intervals.
9. **Decommission from AGX Orin** — Stops and disables the same three services on `agx-orin` (with `failed_when: false` to tolerate already-absent units).

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM using **Qwen2.5-3B-Instruct** (Q4_K_M GGUF quantization) on the Orin Nano, served via `llama-server`. This is a two-playbook flow:

**Phase 1 — Package build artifacts from AGX Orin:**
- Archives `/opt/llama.cpp/build/bin` (precompiled ARM64 SM87 binaries) into `/tmp/llama-bin-orin.tar.gz`.
- Fetches the archive to the control plane via `ansible.builtin.fetch`.

**Phase 2 — Deploy on Orin Nano:**
1. Creates `/opt/llama.cpp/build` and `/opt/models` directories.
2. Unarchives the precompiled ARM64 binaries into the build directory.
3. Downloads the Qwen2.5-3B-Instruct Q4_K_M GGUF model from Hugging Face (300-second timeout).
4. Installs `raphael-router.service` systemd unit:
   - Runs as user `maynard`
   - Sets `LD_LIBRARY_PATH` to include the build bin and CUDA libs
   - Launches `llama-server` with `--ctx-size 8192 --n-gpu-layers 99` on port **8085**
   - `Restart=always` with 5-second restart delay
5. Enables and starts the service; a handler restarts it if the unit file changes.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Relocates Raphael's chat thread and history JSON files from ai-master to Orin Nano's NVMe, keeping the control plane stateless.

### How It Works

| Step | Detail |
|---|---|
| Install NFS client | Installs `nfs-common` on ai-master |
| Create mount point | Ensures `/mnt/raphael-state` exists, owned by `maynard` |
| Persistent NFS mount | Mounts `orin-nano:/opt/raphael-state` at `/mnt/raphael-state` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` |
| Check local state | Stats `chat_threads.json` in `/home/maynard/lab-runner/` on ai-master |
| Check remote state | Stats `/mnt/raphael-state/chat_threads.json` on the NFS mount |
| Migrate if needed | Copies `chat_threads.json` to the remote path (only if local exists and remote does not) |
| Clean up local | Removes `chat_threads.json` and `chat_history.json` from ai-master's runner directory |

The `nofail` and `soft` NFS options ensure ai-master boots cleanly even if Orin Nano is offline.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports a fine-tuned ONNX voice model from the training node and deploys it to the TTS service, then retires legacy TTS instances.

### Three-Phase Flow

**Phase 1 — Export on thinkpad-p53:**
- Finds the newest Lightning `.ckpt` checkpoint (excluding `amy-medium-base.ckpt`).
- Exports it to `raphael.onnx` via `piper.train.export_onnx`.
- Copies the matching `config.json` as `raphael.onnx.json`.
- Fetches both files to `/tmp/raphael-voice/` on the control plane.
- Stops and disables the legacy `raphael-tts` service on thinkpad-p53.

**Phase 2 — Deploy to agx-orin:**
- Copies `raphael.onnx` and `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`.
- Restarts `raphael-tts` and verifies health at `http://localhost:8880/health` (5 retries, 1-second delay).

**Phase 3 — Retire legacy on pi4-worker-01:**
- Stops and disables `raphael-tts` on `pi4-worker-01` (with `ignore_unreachable: true`).

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving OtterWiki to a new node:

1. **Stop container** — `docker-compose down` on the source.
2. **Sync data** — `rsync -aHAX --numeric-ids` of `/opt/otterwiki/app-data/` to the target.
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`; verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up the old host.

---

## Port & Service Summary

| Service | Port | Node | Systemd Unit |
|---|---|---|---|
| raphael-stt | 8001 | orin-nano | `raphael-stt` |
| raphael-tts | 8880 | orin-nano (migrated from agx-orin) | `raphael-tts` |
| raphael-rag | 8002 | orin-nano | `raphael-rag` |
| Qdrant | 6333 | orin-nano | (managed by raphael-rag) |
| raphael-router | 8085 | orin-nano | `raphael-router.service` |
| Raphael control plane | 8090 | ai-master | (lab-runner) |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 13:06 UTC.*
