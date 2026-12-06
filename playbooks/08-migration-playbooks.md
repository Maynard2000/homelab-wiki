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
7. **Systemd enablement** — Enables and starts all three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) with `daemon_reload: true`.
8. **Health verification** — Polls `/health` endpoints on all three ports with 10 retries and 2-second delays.
9. **Decommission from AGX Orin** — Stops and disables the same three services on the AGX Orin node (`failed_when: false` to tolerate already-absent services).

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM on the Orin Nano using pre-compiled ARM64 llama-server binaries from the AGX Orin.

### Data Flow

```
agx-orin: /opt/llama.cpp/build/bin
    → archived to /tmp/llama-bin-orin.tar.gz
    → fetched to control plane /tmp/llama-bin-orin.tar.gz
    → unarchived on orin-nano at /opt/llama.cpp/build/
```

### Configuration

| Setting | Value |
|---|---|
| Model | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` (downloaded from HuggingFace) |
| Port | `8085` |
| Context size | 8192 tokens |
| GPU layers | 99 (full offload) |
| Systemd unit | `raphael-router.service` |
| User | `maynard` |
| Restart policy | `always`, 5-second delay |

The systemd unit sets `LD_LIBRARY_PATH` to include both the llama build directory and `/usr/local/cuda/lib64` for CUDA access.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Relocates chat thread and history JSON files from ai-master to Orin Nano NVMe via NFS, keeping the control plane stateless.

### Key Variables

| Variable | Value |
|---|---|
| `ctrl_user` | `maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `mount_point` | `/mnt/raphael-state` |
| `remote_export` | `orin-nano:/opt/raphael-state` |
| `threads_file` | `/mnt/raphael-state/chat_threads.json` |
| `raphael_port` | `8090` |

### Steps

1. **Install NFS client** — Installs `nfs-common` on ai-master.
2. **Create mount directory** — Ensures `/mnt/raphael-state` exists with mode `0775`.
3. **Persistent NFS mount** — Mounts Orin Nano's `/opt/raphael-state` via NFS with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` and writes to fstab for persistence.
4. **Conditional state migration** — Checks if `chat_threads.json` exists locally on ai-master but not remotely on orin-nano; if so, copies it over with mode `0664`.
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `runner_dir` to enforce statelessness.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from thinkpad-p53 as an ONNX model, deploys it to the AGX Orin TTS service, and retires legacy TTS on pi4-worker-01.

### Pipeline

1. **Find latest checkpoint** — Searches `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts` for the newest `.ckpt` file (excluding `amy-medium-base.ckpt`).
2. **Export to ONNX** — Runs `piper.train.export_onnx` to produce `raphael.onnx` and copies the config as `raphael.onnx.json`.
3. **Fetch to control plane** — Pulls both files to `/tmp/raphael-voice/` on ai-master.
4. **Deploy to AGX Orin** — Copies files to `/opt/raphael-multimodal/tts/voices/` and restarts `raphael-tts`.
5. **Health check** — Verifies TTS health at `http://localhost:8880/health` with retries.
6. **Retire legacy** — Stops and disables `raphael-tts` on both thinkpad-p53 and pi4-worker-01.

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving OtterWiki between nodes:

1. **Stop** the container on the source with `docker-compose down`.
2. **Sync** `/opt/otterwiki/app-data/` via `rsync -aHAX --numeric-ids` to the target.
3. **Update** Ansible inventory (`hosts:` in `otterwiki.yml`) and upstream IP in `pihole.yml`.
4. **Verify** with `--check --diff` dry run, then apply and confirm `http://wiki.home` loads correctly.

---

## Port & Service Summary

| Service | Port | Node | Systemd Unit |
|---|---|---|---|
| raphael-stt | 8001 | orin-nano | `raphael-stt` |
| raphael-tts | 8880 | orin-nano | `raphael-tts` |
| raphael-rag | 8002 | orin-nano | `raphael-rag` |
| Qdrant | 6333 | orin-nano | (container/service) |
| raphael-router | 8085 | orin-nano | `raphael-router.service` |
| Raphael control | 8090 | ai-master | — |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 14:54 UTC.*
