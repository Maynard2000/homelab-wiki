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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp compiled with CUDA support. It currently serves the **Qwen4-35B-A3B-UD-IQ4_XS** model (a 35-billion-parameter Mixture-of-Experts model quantised to IQ4_XS, split across two GGUF shards). The server binds to `0.0.0.0:8080` with a 65,536-token context window, making it the homelab's deep-reasoning engine for high-context strategic tasks.

- **qdrant** — A vector database that stores and indexes embeddings for semantic search. Port `6333` is the standard Qdrant HTTP API. It acts as the retrieval backbone for the RAG pipeline, enabling the node to mirror and serve vector search results alongside the control plane.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port `8002`. It orchestrates document ingestion, embedding, and retrieval-augmented prompting. Recent commits show it now includes **OtterWiki** in its sync scope, sends deleted document paths during incremental sync, and keeps `rag_search` inline when verified lessons match—improving both freshness and latency.

---

## Deployment & Configuration

### Ansible Playbooks

Two key playbooks manage this node:

1. **`setup-agx-orin.yml`** — Baseline provisioning:
   - Configures passwordless sudo for the `maynard` user
   - Sets a static IPv4 address (`192.168.1.128/24`, gateway `192.168.1.1`, DNS `192.168.1.2` and `1.1.1.1`) on interface `eno1` via `nmcli`
   - Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
   - Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
   - Sets Jetson power mode to **MAXN** (mode 0) and creates a `jetson-clocks.service` systemd unit to lock clocks at maximum performance on every boot
   - Ensures Docker is started and enabled

2. **`tune-agx-architect.yml`** — Role-specific tuning:
   - Locks `nvpmodel` to mode 0 and runs `jetson_clocks` for sustained peak performance
   - Deploys the `llama-server.service` systemd unit pointing to the Qwen4-35B model at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
   - Binds the inference server to `0.0.0.0:8080` with a 65,536-token context window
   - Runs as the `maynard` service user

### Systemd Units

| Unit | Purpose |
|------|---------|
| `jetson-clocks.service` | Oneshot at boot; locks CPU/GPU clocks to max |
| `llama-server.service` | CUDA inference server (Qwen4-35B Architect) |
| `qdrant.service` | Vector database |
| `raphael-rag.service` | RAG pipeline orchestrator |

### Data Flow

The node participates in a layered AI architecture:

1. **Inference requests** arrive at `llama-server` on port `8080` from the control plane or other tier-1 nodes.
2. **RAG queries** hit `raphael-rag` on port `8002`, which retrieves relevant context from `qdrant` on port `6333`.
3. **Document sync** runs incrementally—recent commits show deleted document paths are now propagated, and OtterWiki content is synced on every commit, keeping the vector store fresh.
4. The harness uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for orchestrating multi-step tasks, with recent hardening adding 2-stage stall abort, ticket deduplication, max-sequence IDs, and secret redaction.

---

## Future Plans

- **vision-inference** — A vision model service (on-demand) will be added for image/video understanding tasks.
- **ml-offload** — General ML workloads will be offloaded to this node's GPU when tier-1 nodes are saturated.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The core workload—Qwen4-35B runs on this node for deep reasoning tasks |
| **RAG** | Retrieval-Augmented Generation | Combines LLM generation with retrieved context from Qdrant; `raphael-rag` orchestrates this |
| **GGUF** | GPT-Generated Unified Format | The model file format used by llama.cpp; the Qwen4-35B model is split into GGUF shards |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B uses MoE architecture

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:00 AM EST.*
