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
6. **STT server** — Deploys a FastAPI server (`server.py`) with a homelab vocabulary prompt to improve transcription accuracy for domain-specific terms (Raphael, SeaweedFS, Qdrant, etc.).
7. **Systemd enablement** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd services with `daemon_reload: true`.
8. **Health verification** — Hits `/health` on all three ports with up to 10 retries (2-second delay) to confirm services are live.
9. **Decommission from AGX Orin** — Stops and disables the same three services on `agx-orin` (with `failed_when: false` so it won't error if they were never there).

### Data Flow

```
ai-master (/tmp/kokoro-stage/) ──copy──▶ orin-nano (/opt/raphael-multimodal/tts/kokoro/)
                                          orin-nano (/opt/raphael-rag/)
agx-orin (raphael-stt/tts/rag) ◀──stop+disable── decommissioned
```

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM using **Qwen2.5-3B-Instruct** (Q4_K_M GGUF quantization) served by `llama-server` on port `8085`. This model handles quick intent classification before routing requests to larger models.

### Deployment Steps

1. **Cross-node artifact transfer** — Archives `/opt/llama.cpp/build/bin` on `agx-orin` (precompiled ARM64 with SM87 CUDA support), fetches the tarball to the control plane, then unarchives it on `orin-nano` at `/opt/llama.cpp/build/`.
2. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300-second timeout).
3. **Systemd unit** — Writes `raphael-router.service` configured with:
   - `LD_LIBRARY_PATH` pointing to both the llama build and `/usr/local/cuda/lib64`
   - `--ctx-size 8192` and `--n-gpu-layers 99` (full GPU offload)
   - `Restart=always` with 5-second backoff
4. **Handler** — Restarts the service on any config change via a systemd handler.

### Key Ports & Paths

| Component | Path / Port |
|---|---|
| llama-server binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model file | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Router API | `0.0.0.0:8085` |
| Systemd unit | `/etc/systemd/system/raphael-router.service` |

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves chat thread and history JSON files off `ai-master` to an NFS-mounted NVMe share on `orin-nano`, keeping the control plane stateless.

### Deployment Steps

1. **NFS client install** — Installs `nfs-common` on ai-master.
2. **Mount point** — Creates `/mnt/raphael-state/` owned by `maynard` with mode `0775`.
3. **Persistent NFS mount** — Mounts `orin-nano:/opt/raphael-state` at `/mnt/raphael-state` via `/etc/fstab` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` (soft timeouts prevent hangs if orin-nano is down).
4. **Conditional data migration** — Checks if `chat_threads.json` exists locally on ai-master but *not* remotely on orin-nano. If so, copies it over with `remote_src: true`.
5. **Cleanup** — Deletes `chat_threads.json` and `chat_history.json` from ai-master's `/home/maynard/lab-runner/` to enforce statelessness.

### Variables

| Variable | Value |
|---|---|
| `ctrl_user` | `maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `mount_point` | `/mnt/raphael-state` |
| `remote_export` | `orin-nano:/opt/raphael-state` |
| `threads_file` | `/mnt/raphael-state/chat_threads.json` |
| `raphael_port` | `8090` |

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports a fine-tuned Piper TTS checkpoint from `thinkpad-p53` as ONNX, deploys it to `agx-orin`, and retires legacy TTS services on both `thinkpad-p53` and `pi4-worker-01`.

### Deployment Steps

1. **Checkpoint discovery** — Finds the newest `.ckpt` file under `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts`, excluding the base model checkpoint.
2. **ONNX export** — Runs `piper.train.export_onnx` to produce `raphael.onnx` alongside its `raphael.onnx.json` config.
3. **Fetch to control plane** — Pulls both files to `/tmp/raphael-voice/` on ai-master.
4. **Deploy to agx-orin** — Copies ONNX model and config to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
5. **Retire legacy** — Stops and disables `raphael-tts` on `thinkpad-p53` and `pi4-worker-01` (with `ignore_unreachable: true` for the Pi).

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook (not an automated playbook) for moving OtterWiki to a new node:

1. **Stop** the container on the source with `docker-compose down`.
2. **Sync** `/opt/otterwiki/app-data/` via `rsync -aHAX --numeric-ids` to preserve UIDs.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then dry-run with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

---

## Architecture Summary

```
┌─────────────┐   NFS mount    ┌──────────────────────────────────┐
│  ai-master   │──────────────▶│         orin-nano                │
│ (stateless   │               │  raphael-stt   :8001             │
│  control     │               │  raphael-tts   :8880             │
│  plane)      │               │  raphael-rag   :8002             │
│              │               │  qdrant        :6333             │
│              │               │  raphael-router:8085             │
│              │               │  /mnt/raphael-state (NFS export) │
└─────────────┘               └──────────────────────────────────┘
       │                                ▲
       │ fetch/copy                    │ precompiled ARM64 binaries
       ▼                                │
┌─────────────┐               ┌──────────────────────────────────┐
│ thinkpad-p53│               │          agx-orin                │
│ (voice      │──

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 02:46 AM EST.*
