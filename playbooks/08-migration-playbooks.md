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
7. **Systemd activation** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd units with `daemon_reload: true`.
8. **Health verification** — Polls `http://localhost:{port}/health` on each service (up to 10 retries, 2-second delay) to confirm all three are live.
9. **Decommission from AGX Orin** — A second play targets `agx-orin` and stops/disables the same three services there (`failed_when: false` for idempotency).

### Data Flow

```
ai-master (/tmp/kokoro-stage/) ──copy──▶ orin-nano (/opt/raphael-multimodal/tts/kokoro/)
                                           ├── raphael-stt  :8001
                                           ├── raphael-tts  :8880
                                           └── raphael-rag  :8002 → Qdrant :6333
```

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM using **Qwen2.5-3B-Instruct** (Q4_K_M GGUF quantization) on the Orin Nano via `llama-server`. This model handles quick intent classification before routing to larger models.

### Deployment Steps

1. **Artifact packaging** — Archives `/opt/llama.cpp/build/bin` on `agx-orin` (precompiled ARM64 with SM87 support), fetches the tarball to the control plane.
2. **Unarchive on Orin Nano** — Extracts binaries to `/opt/llama.cpp/build/` owned by `maynard`.
3. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face to `/opt/models/` (300-second timeout).
4. **Systemd unit** — Installs `raphael-router.service` with:
   - `--ctx-size 8192`, `--n-gpu-layers 99` (full GPU offload)
   - `LD_LIBRARY_PATH` set to include CUDA libs
   - `Restart=always`, `RestartSec=5`
5. **Enable and start** — Activates the service; a handler restarts it if the unit file changes.

### Key Details

| Parameter | Value |
|---|---|
| Port | `8085` |
| Model | Qwen2.5-3B-Instruct Q4_K_M |
| Context size | 8192 tokens |
| GPU layers | 99 (all) |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves chat thread and history JSON files from ai-master's local disk to Orin Nano's NVMe via an NFS mount, keeping the control plane stateless.

### Deployment Steps

1. **Install NFS client** — Ensures `nfs-common` is present on ai-master.
2. **Mount point** — Creates `/mnt/raphael-state` (owned by `maynard`, mode `0775`).
3. **Persistent NFS mount** — Mounts `orin-nano:/opt/raphael-state` at `/mnt/raphael-state` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` via `ansible.posix.mount` (written to fstab).
4. **Conditional copy** — If `chat_threads.json` exists locally on ai-master but not yet on the remote NVMe, copies it over with `remote_src: true`.
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `runner_dir` (`/home/maynard/lab-runner/`) to enforce statelessness.

### Variables

| Variable | Value |
|---|---|
| `ctrl_user` | `maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `mount_point` | `/mnt/raphael-state` |
| `remote_export` | `orin-nano:/opt/raphael-state` |
| `threads_file` | `/mnt/raphael-state/chat_threads.json` |

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from `thinkpad-p53` as an ONNX model, deploys it to `agx-orin`, and retires legacy TTS instances on other nodes.

### Deployment Flow

1. **Find latest checkpoint** — Searches `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts` for the newest `.ckpt` file (excluding `amy-medium-base.ckpt`).
2. **Export to ONNX** — Runs `piper.train.export_onnx` to produce `raphael.onnx` + `raphael.onnx.json`.
3. **Fetch to control plane** — Copies both files to `/tmp/raphael-voice/` on ai-master.
4. **Deploy to agx-orin** — Copies ONNX model and config to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `:8880/health`.
5. **Retire legacy** — Stops/disables `raphael-tts` on `thinkpad-p53` and `pi4-worker-01` (with `ignore_unreachable: true`).

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container:

1. **Stop** — `docker-compose down` on source.
2. **Sync** — `rsync -aHAX --numeric-ids` of `/opt/otterwiki/app-data/` to target.
3. **Update IaC** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; validate with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up old host.

---

## Architectural Summary

All playbooks enforce the same pattern: **edge nodes own state and GPU workloads; ai-master orchestrates but never persists**. NFS mounts, rsync transfers, and Ansible's `fetch`/`copy` modules move data between nodes, while systemd units and health-check loops guarantee services come up cleanly after migration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 07:00 AM EST.*
