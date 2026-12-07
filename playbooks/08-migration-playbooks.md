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
7. **Systemd activation** — Enables and starts all three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) with `daemon_reload: true`.
8. **Health verification** — Hits `/health` on each service port with up to 10 retries (2-second delay) to confirm readiness.
9. **Decommission from AGX Orin** — A second play targets `agx-orin` and stops/disables the same three services there, freeing GPU and CPU resources.

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys the **raphael-router** service — a fast triage LLM using Qwen2.5-3B-Instruct (Q4_K_M GGUF quantization) on the Orin Nano at port `8085`.

### Deployment Steps

1. **Build artifact transfer** — Archives `/opt/llama.cpp/build/bin` on agx-orin, fetches the tarball to the control plane, then unarchives it on orin-nano under `/opt/llama.cpp/build/`.
2. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300-second timeout).
3. **Systemd unit** — Writes `/etc/systemd/system/raphael-router.service` configured to run `llama-server` with `--ctx-size 8192 --n-gpu-layers 99`, setting `LD_LIBRARY_PATH` to include CUDA libraries.
4. **Enable and start** — Activates the service with a handler that restarts it on config changes.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves persistent chat thread and history JSON files off ai-master onto Orin Nano's NVMe via NFS, keeping the control plane stateless.

### Key Variables

| Variable | Value |
|---|---|
| `ctrl_user` | `maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `mount_point` | `/mnt/raphael-state` |
| `remote_export` | `orin-nano:/opt/raphael-state` |
| `threads_file` | `/mnt/raphael-state/chat_threads.json` |

### Deployment Steps

1. **NFS client install** — Installs `nfs-common` on ai-master.
2. **Mount directory** — Ensures `/mnt/raphael-state` exists with mode `0775`.
3. **Persistent NFS mount** — Mounts `orin-nano:/opt/raphael-state` via NFS with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3`.
4. **Conditional data migration** — Checks if `chat_threads.json` exists locally on ai-master but not yet on orin-nano; if so, copies it over with mode `0664`.
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `runner_dir` to enforce statelessness.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from thinkpad-p53 as an ONNX model, deploys it to agx-orin, and retires legacy TTS services on other nodes.

### Deployment Steps

1. **Checkpoint discovery** — Finds the newest `.ckpt` file under `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts`, excluding the base model.
2. **ONNX export** — Runs `piper.train.export_onnx` to produce `raphael.onnx` alongside its config JSON.
3. **Fetch to control plane** — Pulls both files to `/tmp/raphael-voice/` on ai-master.
4. **Deploy to agx-orin** — Copies ONNX model and config to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `localhost:8880/health`.
5. **Retire legacy** — Stops and disables `raphael-tts` on thinkpad-p53 and pi4-worker-01.

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving OtterWiki between nodes:

1. **Stop** the container on the source node via `docker-compose down`.
2. **Sync** `/opt/otterwiki/app-data/` to the target with `rsync -aHAX --numeric-ids`.
3. **Update** Ansible inventory (`hosts:` in `otterwiki.yml`) and upstream IP in `pihole.yml`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

---

## Data Flow Summary

```
thinkpad-p53 ──(ONNX export)──▶ ai-master ──(copy)──▶ agx-orin / orin-nano
agx-orin ──(tar build artifacts)──▶ ai-master ──(unarchive)──▶ orin-nano
ai-master ──(NFS mount)──▶ orin-nano:/opt/raphael-state
```

All playbooks run under user `maynard` with `become: true`, use systemd for service lifecycle, and include health-check retries to ensure zero-downtime cutover.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:53 AM EST.*
