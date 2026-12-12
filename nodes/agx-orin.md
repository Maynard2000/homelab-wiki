# Node Deep-Dive: agx-orin

## Overview

The **NVIDIA Jetson AGX Orin Developer Kit** (`agx-orin` at `192.168.1.128`) is a tier-2 edge AI node in the homelab, serving as the **deep-strategist** and **edge-ai-worker**. It runs three core services—LLM inference, vector storage, and a RAG pipeline—on ARM64 hardware with CUDA-accelerated GPU inference. The node is fully managed via Ansible playbooks from the control plane and is currently active with zero configuration drift.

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

### What Each Service Does

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a Mixture-of-Experts architecture quantized to IQ4_XS). The model is split across two GGUF shards (`00001-of-00002`). It binds to `0.0.0.0:8080` with a context window of **65,536 tokens**, making it the node's deep-reasoning engine for high-context strategic tasks.

- **qdrant** — A vector database that stores and indexes embeddings for semantic search. It listens on port `6333` and serves as the retrieval backbone for the RAG pipeline. Recent commits show Qdrant is synced on every commit via `sync_rag`, ensuring the vector store stays current with the knowledge base.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port `8002`. It orchestrates document ingestion, embedding, and retrieval. Recent work includes incremental sync with deleted document path tracking, OtterWiki integration, and inline `rag_search` when verified lessons match.

### Future Service (Planned)

- **vision-model** — An on-demand vision inference service, not yet deployed. Will activate when the `vision-inference` role is promoted from future to defined.

---

## Deployment & Wiring

### Ansible Playbooks

The node is configured through two primary playbooks in the `homelab-iac` repository:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Sets static IP `192.168.1.128/24` on `eno1` via `nmcli` (gateway `192.168.1.1`, DNS `192.168.1.2` and `1.1.1.1`)
- Configures passwordless sudo for user `maynard`
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Sets CUDA `PATH` and `LD_LIBRARY_PATH` via `/etc/profile.d/cuda.sh`
- Locks Jetson power mode to **MAXN** (mode 0) via `nvpmodel`
- Creates `jetson-clocks.service` (oneshot) to lock CPU/GPU clocks at boot
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:
- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit pointing to `/opt/llama.cpp/build/bin/llama-server`
- Sets model path to `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Configures bind address `0.0.0.0:8080` with `ctx_size: 65536`
- Runs as user `maynard`

### Data Flow

```
User Query → raphael-rag (:8002)
                ├── rag_search → qdrant (:6333) → relevant chunks
                └── llama-server (:8080) → Qwen4-35B inference
                         └── response with retrieved context
```

The RAG pipeline retrieves relevant document chunks from Qdrant, then feeds them as context to llama-server for grounded generation. Recent commits show the harness uses a **4-phase state machine** (`PLAN → VALIDATE → EXECUTE → UPDATE_STATE`) for orchestrating these interactions.

### Network Topology

- **Upstream**: `eno1` at 1000 Mb/s connects to the homelab LAN
- **DNS**: Primary resolver at `192.168.1.2` (Pi-hole), fallback `1.1.1.1`
- **Peer nodes**: Communicates with `maynard-Z170N-Gaming-5` (tier-1 fast-tactician) and other registered nodes via the control plane

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The core workload — Qwen4-35B runs on this node for deep reasoning tasks |
| **RAG** | Retrieval-Augmented Generation | Combines vector search with LLM generation; `raphael-rag` orchestrates this on port 8002 |
| **GPU** | Graphics Processing Unit | The Orin GPU accelerates CUDA-based inference for llama-server |
| **CPU** | Central Processing Unit | 12× Cortex-A78AE cores handle orchestration and non-GPU workloads |
| **NVMe** | Non-Volatile Memory Express | Fast storage (Fanxiang S501, 119.2 GB) for models and vector data |
| **eMMC** | Embedded MultiMediaCard | Onboard 59.3 GB storage for OS and boot |
| **MoE** | Mixture of Experts | Qwen4-

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 05:48 PM EST.*
