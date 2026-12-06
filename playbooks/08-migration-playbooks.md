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

1. **System dependencies** — Installs `python3-venv`, `python3-pip`, `ffmpeg`, `libsndfile1`, `curl`.
2. **Directory structure** — Creates `/opt/raphael-multimodal/` (with `stt/`, `tts/`, `kokoro/` subdirs) and `/opt/raphael-rag/` (with `qdrant_storage/`, `cache/`).
3. **Python venv** — Creates an isolated virtualenv at `/opt/raphael-multimodal/venv` and installs `fastapi`, `uvicorn`, `faster-whisper`, `kokoro-onnx`, `onnxruntime`, `soundfile`, `numpy`.
4. **Model staging** — Copies pre-staged Kokoro-82M ONNX model (`kokoro-v1.0.onnx`) and voice bundle (`voices-v1.0.bin`) from ai-master staging.
5. **DSP parameters** — Writes `raphael_dsp.json` with fitted pitch lift, pre-emphasis, comb-filter taps/gains, and stereo delay.
6. **STT server** — Deploys a FastAPI server with a homelab vocabulary prompt for domain-specific recognition.
7. **Systemd enablement** — Enables and starts `raphael-stt`, `raphael-tts`, `raphael-rag` on Orin Nano.
8. **Health verification** — Polls `/health` on each service (10 retries, 2s delay).
9. **Decommission** — Stops and disables the same three services on AGX Orin (`failed_when: false` for idempotency).

### Data Flow

```
User audio → Orin Nano :8001 (STT) → text → ai-master control plane
ai-master → Orin Nano :8880 (TTS) → audio response
ai-master → Orin Nano :8002 (RAG) → context retrieval from Qdrant :6333
```

---

## 2. Tier-0 Router Deployment (`deploy_tier0_router.yml`)

### What It Does

Deploys a fast triage router LLM on Orin Nano using **Qwen2.5-3B-Instruct** (Q4_K_M GGUF quantization) served via `llama-server`.

### Key Details

| Parameter | Value |
|---|---|
| Model | `Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| Port | `8085` |
| Context size | 8192 tokens |
| GPU layers | 99 (full offload) |
| Systemd unit | `raphael-router.service` |
| Binary source | Precompiled ARM64 SM87 artifacts from AGX Orin |

### Deployment Flow

1. **Archive binaries** on AGX Orin (`/opt/llama.cpp/build/bin` → `/tmp/llama-bin-orin.tar.gz`).
2. **Fetch** archive to control plane via `ansible.builtin.fetch`.
3. **Unarchive** on Orin Nano into `/opt/llama.cpp/build/`.
4. **Download** model from HuggingFace to `/opt/models/`.
5. **Install systemd unit** with `LD_LIBRARY_PATH` pointing to CUDA libs, then enable and start.

---

## 3. Thread State Offload (`offload-thread-state.yml`)

### What It Does

Makes ai-master stateless by moving `chat_threads.json` and `chat_history.json` to Orin Nano's NVMe, accessed via NFS.

### Mechanism

1. **Install NFS client** (`nfs-common`) on ai-master.
2. **Mount** Orin Nano's `/opt/raphael-state` export at `/mnt/raphael-state` with options: `_netdev,nofail,soft,timeo=30,retrans=3` (persistent via fstab).
3. **Conditional migration** — If local `chat_threads.json` exists on ai-master but not yet on the remote mount, copy it over (preserving ownership for user `maynard`, mode `0664`).
4. **Cleanup** — Remove local state files from ai-master so the control plane remains ephemeral.

### Key Paths

| Item | Path |
|---|---|
| NFS mount point (ai-master) | `/mnt/raphael-state` |
| Remote export (Orin Nano) | `/opt/raphael-state` |
| Thread file | `/mnt/raphael-state/chat_threads.json` |
| Raphael control plane port | `8090` |

---

## 4. Voice Model Migration (`migrate-raphael-voice.yml`)

### What It Does

Exports the latest fine-tuned Piper TTS checkpoint from **thinkpad-p53** as an ONNX model, deploys it to **agx-orin**, and retires legacy TTS on **pi4-worker-01**.

### Flow

1. Find newest `.ckpt` file on thinkpad-p53 (excluding base model).
2. Export to `raphael.onnx` + `raphael.onnx.json` via Piper's `export_onnx` module.
3. Fetch artifacts to ai-master staging (`/tmp/raphael-voice/`).
4. Copy to AGX Orin at `/opt/raphael-multimodal/tts/voices/`.
5. Restart `raphael-tts` on AGX Orin, verify health at `:8880/health`.
6. Stop and disable legacy `raphael-tts` on pi4-worker-01.

---

## 5. OtterWiki Migration

A manual runbook (not an Ansible playbook) for moving OtterWiki:

1. Stop container on source (`docker-compose down`).
2. `rsync -aHAX --numeric-ids` app data to target.
3. Update `hosts:` in `otterwiki.yml` and upstream IP in `pihole.yml`.
4. Verify with `--check --diff`, then apply.
5. Confirm `http://wiki.home` loads, then clean up old host.

---

## Design Principles

- **Stateless control plane**: ai-master holds no persistent state; all mutable data lives on Orin Nano NVMe via NFS.
- **Idempotent decommissioning**: Old services are stopped with `failed_when: false` to avoid breaking re-runs.
- **Health-gated cutover**: Services are verified healthy before the source is decommissioned.
- **Artifact relay through control plane**: Build artifacts and models are archived on GPU nodes, fetched to ai-master, then pushed to targets — avoiding direct inter-node SSH dependencies.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:41 UTC.*
