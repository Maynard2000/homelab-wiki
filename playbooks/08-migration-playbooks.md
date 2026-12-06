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
7. **Systemd activation** — Enables and starts all three services (`raphael-stt`, `raphael-tts`, `raphael-rag`) with `daemon_reload: true`.
8. **Health verification** — Polls `/health` on each service port with up to 10 retries at 2-second intervals.
9. **Decommission old node** — Stops and disables the same three services on `agx-orin` (with `failed_when: false` for idempotency).

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM on the Orin Nano using pre-compiled ARM64 binaries from the AGX Orin.

### Architecture

| Component | Detail |
|---|---|
| Model | Qwen2.5-3B-Instruct Q4_K_M GGUF |
| Inference engine | llama-server (ARM64 SM87 build) |
| Port | `8085` |
| Context size | 8192 tokens |
| GPU layers | 99 (full offload) |
| Systemd unit | `raphael-router.service` |

### Deployment Flow

1. **Archive binaries on AGX Orin** — Tarballs `/opt/llama.cpp/build/bin` and fetches to control plane at `/tmp/llama-bin-orin.tar.gz`.
2. **Unarchive on Orin Nano** — Extracts to `/opt/llama.cpp/build/`.
3. **Download model** — Pulls Qwen2.5-3B GGUF from Hugging Face to `/opt/models/`.
4. **Write systemd unit** — Creates `raphael-router.service` with `LD_LIBRARY_PATH` pointing to CUDA libs, runs as `maynard`, restarts on failure with 5-second backoff.
5. **Enable and start** — Activates the service immediately.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves chat thread and history JSON files off ai-master to Orin Nano NVMe via NFS, keeping the control plane stateless.

### Key Variables

| Variable | Value |
|---|---|
| `ctrl_user` | `maynard` |
| `runner_dir` | `/home/maynard/lab-runner` |
| `mount_point` | `/mnt/raphael-state` |
| `remote_export` | `orin-nano:/opt/raphael-state` |
| `threads_file` | `/mnt/raphael-state/chat_threads.json` |

### Steps

1. **Install NFS client** — Ensures `nfs-common` is present on ai-master.
2. **Create mount directory** — `/mnt/raphael-state` owned by `maynard`.
3. **Persistent NFS mount** — Mounts Orin Nano's `/opt/raphael-state` via NFS with `_netdev,nofail,soft,timeo=30,retrans=3` options written to fstab.
4. **Conditional copy** — If `chat_threads.json` exists locally but not remotely, copies it to the NFS mount (preserving ownership, mode `0664`).
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `lab-runner` directory to enforce statelessness.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from thinkpad-p53 as ONNX, deploys it to AGX Orin, and retires legacy TTS services on other nodes.

### Multi-Host Flow

| Host | Action |
|---|---|
| `thinkpad-p53` | Finds newest `.ckpt`, exports to `raphael.onnx` + config, fetches to control plane, stops legacy `raphael-tts` |
| `agx-orin` | Copies ONNX model to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, verifies health on port `8880` |
| `pi4-worker-01` | Stops and disables legacy `raphael-tts` (ignored if unreachable) |

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook for moving OtterWiki between nodes:

1. **Stop container** — `docker-compose down` on source.
2. **Rsync data** — `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update playbooks** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`.
4. **Verify** — Confirm `http://wiki.home` loads correctly, then decommission old host.

---

## Data Flow Summary

```
thinkpad-p53 ──(ONNX export)──▶ ai-master ──(copy)──▶ agx-orin / orin-nano
agx-orin ──(tar binaries)──▶ ai-master ──(unarchive)──▶ orin-nano
ai-master ──(NFS mount)──▶ orin-nano:/opt/raphael-state
```

All playbooks run under `become: true` (root), use user `maynard` for service ownership, and target systemd-managed services with health-check verification before declaring success.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 20:55 UTC.*
