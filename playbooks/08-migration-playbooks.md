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
7. **Systemd enablement** — Enables and starts `raphael-stt`, `raphael-tts`, and `raphael-rag` as systemd units on Orin Nano with `daemon_reload: true`.
8. **Health verification** — Hits `/health` on all three ports (`8001`, `8880`, `8002`) with up to 10 retries at 2-second intervals.
9. **Decommission from AGX Orin** — Stops and disables the same three services on the AGX Orin (`failed_when: false` to tolerate already-absent units).

### Data Flow

```
ai-master (/tmp/kokoro-stage/) ──copy──▶ orin-nano (/opt/raphael-multimodal/tts/kokoro/)
                                              │
                                              ▼
                                    systemd: raphael-stt  :8001
                                    systemd: raphael-tts  :8880
                                    systemd: raphael-rag  :8002
                                              │
                                    Qdrant storage: /opt/raphael-rag/qdrant_storage/
```

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM using **Qwen2.5-3B-Instruct** (Q4_K_M GGUF quantization) on the Orin Nano. This model acts as a lightweight first-pass classifier before requests hit larger models.

### Deployment Steps

1. **Artifact packaging on AGX Orin** — Archives precompiled ARM64 SM87 `llama-server` binaries from `/opt/llama.cpp/build/bin` into `/tmp/llama-bin-orin.tar.gz`, then fetches the archive to the control plane.
2. **Unarchive on Orin Nano** — Extracts binaries to `/opt/llama.cpp/build/` owned by `maynard`.
3. **Model download** — Pulls `Qwen2.5-3B-Instruct-Q4_K_M.gguf` from Hugging Face into `/opt/models/` (300s timeout).
4. **Systemd unit** — Writes `/etc/systemd/system/raphael-router.service` configured to run `llama-server` with `--ctx-size 8192 --n-gpu-layers 99` on port `8085`, with `Restart=always` and `RestartSec=5`.
5. **Enable and start** — Activates the service immediately.

| Component | Detail |
|---|---|
| Model | Qwen2.5-3B-Instruct, Q4_K_M GGUF |
| Port | `8085` |
| GPU layers | 99 (full offload) |
| Context size | 8192 tokens |
| Systemd unit | `raphael-router.service` |

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Relocates chat thread and history JSON files from ai-master's local filesystem to Orin Nano's NVMe via an NFS mount, keeping the control plane stateless.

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
3. **Persistent NFS mount** — Mounts `orin-nano:/opt/raphael-state` at `/mnt/raphael-state` with options `defaults,_netdev,nofail,soft,timeo=30,retrans=3` via `ansible.posix.mount`.
4. **Conditional data migration** — Checks if `chat_threads.json` exists locally on ai-master but *not* remotely on orin-nano. If so, copies it over with `remote_src: true` and mode `0664`.
5. **Cleanup** — Removes `chat_threads.json` and `chat_history.json` from ai-master's `runner_dir` to enforce statelessness.

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from **thinkpad-p53** as an ONNX model, deploys it to **agx-orin**, and retires legacy TTS services on other nodes.

### Multi-Host Flow

| Host | Action |
|---|---|
| `thinkpad-p53` | Finds newest `.ckpt` (excluding `amy-medium-base.ckpt`), exports to `raphael.onnx` via `piper.train.export_onnx`, copies `config.json` alongside it, fetches both to `/tmp/raphael-voice/` on control plane, stops legacy `raphael-tts` |
| `agx-orin` | Copies `raphael.onnx` + `raphael.onnx.json` to `/opt/raphael-multimodal/tts/voices/`, restarts `raphael-tts`, verifies health at `:8880/health` |
| `pi4-worker-01` | Stops and disables legacy `raphael-tts` (tolerates unreachable) |

---

## 5. OtterWiki Migration (`migrate-otterwiki.md`)

A manual runbook (not an automated playbook) for moving OtterWiki to a new node:

1. **Stop** — `docker-compose down` on source.
2. **Sync** — `rsync -aHAX --numeric-ids` of `/opt/otterwiki/app-data/` to target.
3. **Update IaC** — Change `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`, verify with `--check --diff`.
4. **Verify** — Confirm `http://wiki.home` loads correctly, then clean up old host.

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
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 11:26 AM EST.*
