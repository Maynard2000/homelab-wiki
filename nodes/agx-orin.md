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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a Mixture-of-Experts architecture quantized to IQ4_XS). The model file is a split GGUF at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The server binds to `0.0.0.0:8080` with a 65 536-token context window, making it the homelab's deep-reasoning engine for high-context strategic tasks.

- **qdrant** — A vector database that stores and indexes embeddings for semantic search. It listens on port `6333` and serves as the retrieval backbone for the RAG pipeline. When documents are synced, their embeddings are upserted into Qdrant collections so that similarity queries can find relevant context quickly.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port `8002`. It orchestrates document ingestion, chunking, embedding, and retrieval. Recent commits show it now handles incremental sync (including deleted document paths), includes OtterWiki in its sync scope, and syncs Qdrant on every commit. It also supports inline `rag_search` when verified lessons match, keeping responses grounded.

---

## Deployment & Configuration

### Ansible Playbooks

Two key playbooks manage this node:

1. **`setup-agx-orin.yml`** — Baseline provisioning:
   - Sets static IP `192.168.1.128/24` with gateway `192.168.1.1` and DNS `192.168.1.2 1.1.1.1` via `nmcli` on interface `eno1`.
   - Configures passwordless sudo for user `maynard`.
   - Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
   - Sets CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) via `/etc/profile.d/cuda.sh`.
   - Locks Jetson power mode to **MAXN** (`nvpmodel -m 0`) and creates a `jetson-clocks.service` oneshot unit to lock CPU/GPU clocks at maximum on every boot.
   - Ensures Docker is started and enabled.

2. **`tune-agx-architect.yml`** — Role-specific tuning:
   - Re-applies MAXN power mode and `jetson_clocks` for maximum inference throughput.
   - Deploys the `llama-server.service` systemd unit configured for the Architect role: binds `0.0.0.0:8080`, loads the Qwen4-35B-A3B model, sets context size to 65 536 tokens, and runs as user `maynard`.

### Data Flow

```
User Query → raphael-rag (:8002)
                ├── rag_search → qdrant (:6333) → relevant chunks
                └── llama-server (:8080) → grounded LLM response
```

1. A query arrives at **raphael-rag** on port 8002.
2. raphael-rag performs a semantic search against **qdrant** (port 6333) to retrieve relevant document chunks.
3. The retrieved context is injected into the prompt sent to **llama-server** (port 8080).
4. llama-server generates a grounded response using the Qwen4-35B model with CUDA-accelerated inference.

### Systemd Units Summary

| Unit | Type | Purpose |
|------|------|---------|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | simple | LLM inference (Qwen4-35B) |
| `qdrant.service` | simple | Vector DB |
| `raphael-rag.service` | simple | RAG pipeline |

---

## Recent Changes (from Git)

- **Harness refactor**: Extracted a 4-phase state machine (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for safer tool execution.
- **Watchdog hardening**: 2-stage stall abort, ticket deduplication, max-seq IDs, and secret redaction.
- **RAG improvements**: Incremental sync now sends deleted document paths; OtterWiki included in sync scope; Qdrant synced on every commit.
- **Tool safety**: `TOOL SAFETY INVARIANT` synced with `harness_policy.MUTATING_TOOLS`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The core workload — agx-orin runs Qwen4-35B for deep reasoning tasks. |
| **RAG** | Retrieval-Augmented Generation | Combines vector search with LLM generation to ground responses in real documents. |
| **GGUF** | GPT-Generated Unified Format | The model file format

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:17 AM EST.*
