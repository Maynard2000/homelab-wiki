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
6. **STT server** — Deploys a FastAPI server (`server.py`) with a homelab vocabulary prompt for domain-specific recognition of terms like "SeaweedFS", "Tailscale", "Proxmox", etc.
7. **Systemd enablement** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` with `daemon_reload: true`.
8. **Health verification** — Hits `http://localhost:{port}/health` on each service with up to 10 retries (2-second delay).
9. **Decommission old node** — A second play targets `agx-orin` to stop and disable the same three services there (`failed_when: false` for idempotency).

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM (Qwen2.5-3B-Instruct, Q4_K_M GGUF) on the Orin Nano at port `8085`. This model handles quick intent classification before routing requests to larger models.

### Deployment Steps

1. **Build artifact transfer** — Archives `/opt/llama.cpp/build/bin` on `agx-orin` into `/tmp/llama-bin-orin.tar.gz`, then fetches it to the control plane.
2. **Unarchive on Orin Nano** — Extracts precompiled ARM64 SM87 binaries into `/opt/llama.cpp/build/`.
3. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300-second timeout).
4. **Systemd unit** — Writes `/etc/systemd/system/raphael-router.service` configured to run `llama-server` with `--ctx-size 8192 --n-gpu-layers 99`, `LD_LIBRARY_PATH` pointing to CUDA libs, and `Restart=always`.
5. **Enable and start** — Activates the service with a handler for restart on config change.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Moves chat thread and history JSON files off ai-master onto Orin Nano's NVMe via a persistent NFS mount, keeping the control plane stateless.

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
2. **Create mount directory** — `/mnt/raphael-state` owned by `maynard` with mode `0775`.
3. **Persistent NFS mount** — Mounts `orin-nano:/opt/raphael-state` via `ansible.posix.mount` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` and `state: mounted` (writes to `/etc/fstab`).
4. **Conditional data migration** — Checks if `chat_threads.json` exists locally on ai-master but *not* remotely on Orin Nano. If so, copies it with `remote_src: true` and mode `0664`.
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `runner_dir` so the control plane stays stateless.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from `thinkpad-p53` to ONNX format, deploys it to `agx-orin`, and retires legacy TTS services on both `thinkpad-p53` and `pi4-worker-01`.

### Deployment Steps

1. **Find latest checkpoint** — Searches `/opt/piper/piper-repo/lightning_logs` and `/opt/raphael-tts` for `.ckpt` files (excluding `amy-medium-base.ckpt`), sorted by modification time.
2. **Export to ONNX** — Runs `piper.train.export_onnx` with the selected checkpoint, outputting `raphael.onnx` to `/opt/raphael-tts/exported/`.
3. **Copy config** — Places `config.json` alongside as `raphael.onnx.json`.
4. **Fetch to control plane** — Pulls both files to `/tmp/raphael-voice/` on ai-master.
5. **Deploy to agx-orin** — Copies ONNX model and config to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, and verifies health at `http://localhost:8880/health`.
6. **Retire legacy nodes** — Stops and disables `raphael-tts` on `thinkpad-p53` and `pi4-worker-01` (with `ignore_unreachable: true` for pi4).

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook (not an automated playbook) for moving the OtterWiki container:

1. **Stop container** — `docker-compose -f /opt/otterwiki/docker-compose.yml down` on source.
2. **Sync data** — `rsync -aHAX --numeric-ids /opt/otterwiki/app-data/` to target node.
3. **Update inventory** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`; verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads and logins work before cleaning up old host.

---

## Data Flow Summary

```
thinkpad-p53 ──(ONNX export)──▶ ai-master ──(copy)──▶ agx-orin
agx-orin ──(tar+fetch)──▶ ai-master ──(unarchive)──▶ orin-nano
ai-master ──(NFS mount)──▶ orin-nano:/opt/raphael-state
agx-orin ──(decommission)──▶ orin-nano takes over STT/TTS/RAG
```

All playbooks run under user `maynard` with `become: true`, use systemd for service lifecycle, and enforce the stateless control plane principle by removing local state after successful migration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:50 UTC.*
