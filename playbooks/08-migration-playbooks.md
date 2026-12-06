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
6. **STT server** — Deploys a FastAPI server (`server.py`) with a homelab vocabulary prompt to improve transcription accuracy for infrastructure terms like "SeaweedFS," "Qdrant," and "Proxmox."
7. **Systemd enablement** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd services on Orin Nano.
8. **Health verification** — Hits `/health` on all three ports with up to 10 retries (2-second delay) to confirm services are live.
9. **Decommission from AGX Orin** — Stops and disables the same three services on the AGX Orin (`failed_when: false` so it won't break if they were already gone).

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM — **Qwen2.5-3B-Instruct** quantized to Q4_K_M GGUF — on the Orin Nano. This model acts as a lightweight first-pass classifier that routes incoming requests to the appropriate downstream service.

### Deployment Steps

1. **Cross-node artifact transfer** — Archives the precompiled ARM64 SM87 `llama-server` binaries from `/opt/llama.cpp/build/bin` on the AGX Orin, fetches them to the control plane, then unarchives them on Orin Nano. This avoids recompiling on the target.
2. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300-second timeout).
3. **Systemd unit** — Writes `/etc/systemd/system/raphael-router.service` configured to run `llama-server` with `--ctx-size 8192 --n-gpu-layers 99` on port `8085`, running as user `maynard` with `LD_LIBRARY_PATH` pointing to the CUDA libs.
4. **Enable and start** — Reloads systemd daemon, enables the unit, and starts it. A handler restarts the service if the unit file changes.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves persistent chat thread and history JSON files off ai-master onto Orin Nano's NVMe via an NFS mount, keeping the control plane stateless.

### Key Variables

| Variable | Value |
|---|---|
| `ctrl_user` | `maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `mount_point` | `/mnt/raphael-state` |
| `remote_export` | `orin-nano:/opt/raphael-state` |
| `threads_file` | `/mnt/raphael-state/chat_threads.json` |

### Deployment Steps

1. **Install NFS client** — Ensures `nfs-common` is installed on ai-master.
2. **Create mount directory** — Creates `/mnt/raphael-state` owned by `maynard`.
3. **Persistent NFS mount** — Mounts `orin-nano:/opt/raphael-state` at `/mnt/raphael-state` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` — the `nofail` and `soft` flags ensure ai-master boots cleanly even if Orin Nano is down.
4. **Conditional data migration** — Checks if `chat_threads.json` exists locally on ai-master but *not* remotely on Orin Nano. If so, copies it over with `remote_src: true`.
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `lab-runner` directory to enforce statelessness.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from thinkpad-p53 as an ONNX model, deploys it to the AGX Orin's TTS service, and retires legacy TTS instances on other nodes.

### Deployment Steps

1. **Find latest checkpoint** — Searches `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts` for the newest `.ckpt` file (excluding the base model).
2. **Export to ONNX** — Runs `piper.train.export_onnx` to produce `raphael.onnx` and copies the companion `config.json` as `raphael.onnx.json`.
3. **Fetch to control plane** — Pulls both files to `/tmp/raphael-voice/` on ai-master.
4. **Deploy to AGX Orin** — Copies the ONNX model and config into `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
5. **Retire legacy nodes** — Stops and disables `raphael-tts` on `pi4-worker-01` (with `ignore_unreachable: true` for resilience).

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving the OtterWiki container:

1. **Stop** the container on the source node via `docker-compose down`.
2. **Sync data** — `rsync -aHAX --numeric-ids` the `/opt/otterwiki/app-data/` directory to the target.
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work, then clean up the old host.

---

## Data Flow Summary

```
thinkpad-p53 ──(ONNX export)──▶ ai-master ──(copy)──▶ agx-orin / orin-nano
agx-orin ──(tar+fetch)──▶ ai-master ──(unarchive)──▶ orin-nano
ai-master ──(NFS mount)──▶ orin-nano:/opt/raphael-state
```

All playbooks run under `become: true` (root), target user `maynard`, and use systemd for service lifecycle management. Health checks with retries ensure services are verified before the playbook completes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 16:52 UTC.*
