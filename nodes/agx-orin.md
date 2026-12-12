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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a 35-billion-parameter Mixture-of-Experts model quantized to IQ4_XS, split across 2 GGUF shards). The model file lives at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The server binds to `0.0.0.0:8080` with a context window of **65,536 tokens**, making it the homelab's deep-reasoning engine for high-context strategic tasks.

- **qdrant** — A vector database that stores and indexes embeddings for semantic search. Port `6333` exposes both its REST API and gRPC interface. It acts as the retrieval backbone for the RAG pipeline, enabling the node to find relevant documents by meaning rather than keyword matching.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port `8002`. It orchestrates the flow: ingest documents → chunk → embed → store in Qdrant → retrieve relevant chunks at query time → augment LLM prompts with retrieved context. Recent commits show it now handles **incremental sync** (including deleted document paths), syncs with OtterWiki, and keeps `rag_search` inline when verified lessons match.

---

## Deployment & Configuration

### Ansible Playbooks

Two key playbooks manage this node:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Sets static IP `192.168.1.128/24` on `eno1` via `nmcli` (gateway `192.168.1.1`, DNS `192.168.1.2` and `1.1.1.1`)
- Configures passwordless sudo for the `maynard` user
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Sets CUDA `PATH` and `LD_LIBRARY_PATH` via `/etc/profile.d/cuda.sh`
- Locks Jetson power mode to **MAXN** (mode 0) via `nvpmodel -m 0`
- Creates a `jetson-clocks.service` oneshot unit to lock CPU/GPU clocks at maximum on every boot
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:
- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role with the Qwen4-35B model, 65K context, and `0.0.0.0:8080` binding

### Systemd Unit Details

The `llama-server.service` unit is deployed as a systemd service with:
- **Description:** llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
- **Dependency:** `After=network.target`
- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Service user:** `maynard`

The `jetson-clocks.service` is a `Type=oneshot` unit with `RemainAfterExit=yes`, ensuring clocks are locked once at boot and the unit stays in an "active" state.

### Data Flow

```
User Query → raphael-rag (:8002)
                ├── Embed query → Qdrant (:6333) → retrieve top-k chunks
                └── Augment prompt → llama-server (:8080) → streamed response
```

Document ingestion flows through `sync_rag`, which now performs incremental syncs (including deletions) and syncs Qdrant on every commit.

---

## Future Plans

The node YAML declares two future roles not yet active:
- **`vision-inference`** — A vision model service (on-demand, port/unit TBD via inventory variables)
- **`ml-offload`** — General ML offloading workloads

These are excluded from drift calculations and represent planned expansion of the node's capabilities.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The core workload — agx-orin runs Qwen4-35B for deep reasoning tasks |
| **RAG** | Retrieval-Augmented Generation | Combines LLM generation with document retrieval from Qdrant for grounded, factual answers |
| **GPU** | Graphics Processing Unit | The Orin GPU accelerates llama.cpp inference via CUDA |
| **CPU** | Central Processing Unit | 12 Cortex-A78AE cores handle orchestration and pre/post-processing |
| **NVMe** | Non-Volatile Memory Express | Fast SSD interface — the Fanxiang S501 NVMe stores models and Qdrant data |
| **eMMC** | Embedded MultiMediaCard | Onboard flash storage (59.3 GB) — typically holds the OS |
| **MoE** | M

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:07 PM EST.*
