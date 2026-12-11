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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA GPU acceleration. It currently serves the **Qwen4-35B-A3B-UD-IQ4_XS** model (a quantized GGUF file split across two shards). The model is loaded at port `8080` and bound to `0.0.0.0`, making it reachable from other nodes on the LAN. The context window is set to **65,536 tokens**, enabling high-context deep reasoning tasks.

- **qdrant** — A vector database that stores document embeddings for semantic search. It listens on port `6333` and serves as the retrieval backbone for the RAG pipeline. When documents are synced (including OtterWiki pages), their embeddings are upserted into Qdrant so that downstream queries can find relevant context.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port `8002`. It orchestrates document ingestion, incremental sync (including deletion of removed document paths), and semantic search. Recent commits show it now includes OtterWiki in `sync_rag` and syncs Qdrant on every commit, keeping the knowledge base fresh.

---

## Deployment & Wiring

### Ansible Playbooks

Two key playbooks manage this node:

1. **`setup-agx-orin.yml`** — Baseline provisioning:
   - Configures passwordless sudo for user `maynard`
   - Sets static IP `192.168.1.128/24` on `eno1` via `nmcli` (gateway `192.168.1.1`, DNS `192.168.1.2` + `1.1.1.1`)
   - Installs build toolchain (`cmake`, `build-essential`, `python3-venv`, `git`, `curl`, `htop`, `tmux`)
   - Configures CUDA environment variables in `/etc/profile.d/cuda.sh`
   - Sets Jetson power mode to **MAXN** (mode 0) and creates a `jetson-clocks.service` to lock clocks at maximum on every boot
   - Ensures Docker is started and enabled

2. **`tune-agx-architect.yml`** — Role-specific tuning:
   - Re-applies `nvpmodel -m 0` and `jetson_clocks` for sustained performance
   - Deploys the `llama-server.service` systemd unit pointing to the Qwen4-35B model at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
   - Binds to `0.0.0.0:8080` with a 65,536-token context window

### Data Flow

```
User Query → raphael-rag (:8002)
                │
                ├─► qdrant (:6333) — semantic vector search
                │         ▲
                │         │ (embeddings upserted via sync_rag)
                │         │
                └─► llama-server (:8080) — LLM inference
                          with retrieved context injected
```

Documents are synced incrementally (including deletions) from the IaC repo and OtterWiki. Each commit triggers a Qdrant sync, ensuring the vector store stays current. The RAG service then retrieves relevant chunks from Qdrant and passes them as context to llama-server for grounded generation.

### Systemd Units

| Unit | Purpose |
|------|---------|
| `jetson-clocks.service` | Oneshot: locks CPU/GPU clocks to max at boot |
| `llama-server.service` | Long-running: CUDA inference server |
| `qdrant.service` | Long-running: vector database |
| `raphael-rag.service` | Long-running: RAG orchestration API |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The core workload — Qwen4-35B runs on this node for deep reasoning tasks |
| **RAG** | Retrieval-Augmented Generation | Combines vector search with LLM generation to ground answers in real documents |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp for efficient inference |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform enabling accelerated inference on the Orin GPU |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the Fanxiang S501 NVMe drive holds models and data |
| **eMMC** | Embedded MultiMediaCard | Onboard flash storage (59.3 GB) used for OS and boot partitions |
| **IaC** | Infrastructure as Code | Ansible playbooks declaratively manage this node's entire configuration |
| **PXE** | Preboot Execution Environment | Network boot protocol used by other homelab workers (not this node directly) |
| **DNS** | Domain Name System | Configured to use Pi-hole (`192.168.1.2`) as primary resolver |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:15 AM EST.*
