# Node Deep-Dive: agx-orin

## Overview

The **NVIDIA Jetson AGX Orin Developer Kit** (`agx-orin` at `192.168.1.128`) is a tier-2 edge AI node in the homelab, serving as a deep-strategist and edge-ai-worker. It runs three core services—LLM inference, vector storage, and a RAG pipeline—on ARM64 hardware with CUDA-accelerated GPU inference. The node is fully managed via Ansible playbooks from the control plane and is currently active with zero configuration drift.

---

## Hardware Specifications

| Component | Detail |
|-----------|--------|
| **Model** | NVIDIA Jetson AGX Orin Developer Kit |
| **Architecture** | aarch64 (ARM64) |
| **CPU** | 12× Cortex-A78AE @ 2201.6 MHz |
| **GPU/Accelerator** | Orin (nvgpu), driver 540.4.0 |
| **Storage** | 59.3 GB eMMC + 119.2 GB NVMe (Fanxiang S501) |
| **Network** | `eno1` — 1000 Mb/s Ethernet |
| **Wireless** | Realtek RTL8822CE 802.11ac (down) |
| **BIOS** | 36.4.7-gcid-42132812 (2025-09-18) |
| **Node** | `agx-orin` (`192.168.1.128`) |

---

## Roles

| State | Roles |
|-------|-------|
| **Defined (intent)** | `tier-2-deep-strategist`, `edge-ai-worker` |
| **Detected (reality)** | `tier-2-deep-strategist`, `edge-ai-worker` |
| **Future (planned)** | `vision-inference`, `ml-offload` |

No drift exists between defined and detected roles — the node is operating exactly as intended.

---

## Services Running on agx-orin

Three systemd services are defined, enabled, and confirmed running:

| Service | Port | Unit | Status |
|---------|------|------|--------|
| **llama-server** | 8080 | `llama-server.service` | running |
| **qdrant** | 6333 | `qdrant.service` | running |
| **raphael-rag** | 8002 | `raphael-rag.service` | running |

**What each service does:**

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a 35-billion-parameter Mixture-of-Experts model quantized to IQ4_XS format, split across 2 GGUF shards). The model is loaded at `:8080` and bound to `0.0.0.0` for network-wide access. Context window is set to **65,536 tokens**, enabling deep-strategist reasoning over long documents.

- **qdrant** — A vector database that stores and retrieves high-dimensional embeddings. It powers semantic search across the homelab's knowledge base, enabling the RAG pipeline to find relevant document chunks by meaning rather than keyword matching.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service. It orchestrates the flow: ingest documents → chunk → embed → store in Qdrant → retrieve relevant chunks at query time → augment the LLM prompt with retrieved context. Recent commits show it now handles incremental sync (including deleted document paths) and syncs Qdrant on every commit.

---

## Deployment & Configuration

### Ansible Playbooks

The node is configured through two primary playbooks:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Sets static IP `192.168.1.128/24` via NetworkManager (`nmcli`) on interface `eno1`
- Configures DNS to `192.168.1.2` (Pi-hole) and `1.1.1.1` (Cloudflare)
- Grants passwordless sudo to user `maynard`
- Installs build toolchain: `cmake`, `build-essential`, `python3-venv`, `git`, `curl`, `htop`, `tmux`
- Sets CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) via `/etc/profile.d/cuda.sh`
- Locks Jetson power mode to **MAXN** (mode 0) for maximum GPU/CPU performance
- Creates a `jetson-clocks.service` oneshot unit to lock clocks at boot
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:
- Re-applies `nvpmodel -m 0` and `jetson_clocks` for sustained performance
- Deploys the `llama-server.service` systemd unit configured for the Architect role
- Points to model path: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Binds to `0.0.0.0:8080` with 65536 context size
- Runs as user `maynard`

### Systemd Unit Architecture

```
jetson-clocks.service (oneshot, boot-time)
    └── Locks CPU/GPU clocks to max frequency

llama-server.service (persistent)
    └── /opt/llama.cpp/build/bin/llama-server
        --model /opt/models/.../Qwen4-35B-A3B-UD-IQ4_XS-*.gguf
        --host 0.0.0.0 --port 8080 --ctx-size 65536

qdrant.service (persistent)
    └── Vector DB on port 6333

raphael-rag.service (persistent)
    └── RAG pipeline on port 8002
```

### Data Flow

1. **Document ingestion** → `raphael-rag` chunks and embeds documents, stores vectors in `qdrant`
2. **Query time** → `raphael-rag` retrieves top-k relevant chunks from `qdrant`
3. **Generation** → Retrieved context is injected into the prompt sent to `llama-server` on port 8080
4. **Response** → LLM generates a grounded answer using the retrieved knowledge

### Network Wiring

- **Inbound**: Port 8080 (LLM API), 6333 (Qdrant API), 8002 (RAG API) — all accessible on the `192.168.1.0/24` LAN
- **DNS**: Resolves via Pi-hole at `192.168.1.2`
- **Gateway**: `192.168.1.1`
- **Interface**: `eno1` at 1 Gb/s (wired only; WiFi is down)

---

## Recent Changes (from Git)

Recent commits reflect ongoing hardening and RAG pipeline improvements:
- **Tool safety invariant** synced with harness policy for mutating tools
- **Watchdog hardening**: 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction
- **Harness refactor**: 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE)
- **RAG sync improvements**: Incremental sync now sends deleted document paths; OtterWiki included in sync; Qdrant synced on every commit

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 03:18 PM EST.*
