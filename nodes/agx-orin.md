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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a 35-billion-parameter Mixture-of-Experts model quantized to IQ4_XS format, split across two GGUF shards). Binds to `0.0.0.0:8080` with a 65 536-token context window, making it the homelab's deep-reasoning engine for high-context strategic tasks.
- **qdrant** — A vector database that stores and indexes embeddings for semantic search. Port `6333` exposes its REST API. Acts as the RAG mirror for the node, enabling fast nearest-neighbor lookups against stored knowledge chunks.
- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port `8002`. It orchestrates document ingestion, embedding, and retrieval, feeding relevant context to the LLM before inference. Recent commits show it now handles incremental sync (including deleted document paths) and integrates with OtterWiki for knowledge sourcing.

---

## How It Is Deployed and Wired Together

### Ansible Playbooks

Two key playbooks manage this node from the control plane:

1. **`setup-agx-orin.yml`** — Baseline provisioning:
   - Sets a static IP (`192.168.1.128/24`, gateway `192.168.1.1`, DNS `192.168.1.2` + `1.1.1.1`) via `nmcli` on interface `eno1`.
   - Configures passwordless sudo for user `maynard`.
   - Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
   - Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`.
   - Sets Jetson power mode to **MAXN** (mode 0) for maximum performance.
   - Creates a `jetson-clocks.service` systemd oneshot unit to lock CPU/GPU clocks at boot.
   - Ensures Docker is started and enabled.

2. **`tune-agx-architect.yml`** — Role-specific tuning:
   - Re-applies `nvpmodel -m 0` and `jetson_clocks` to guarantee maximum power.
   - Deploys the `llama-server.service` systemd unit configured for the Architect role: model path `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`, binding `0.0.0.0:8080`, context size 65 536 tokens, running as user `maynard`.

### Data Flow

```
User Query → raphael-rag (:8002)
                │
                ├─► qdrant (:6333) — vector similarity search
                │       returns relevant context chunks
                │
                └─► llama-server (:8080) — LLM inference
                        uses retrieved context + prompt
                        returns generated response
```

The RAG pipeline queries Qdrant for semantically relevant documents, assembles them into a prompt, and sends the augmented request to llama-server for generation. This two-stage retrieval-then-generate pattern keeps responses grounded in the homelab's curated knowledge base.

### Systemd Unit Summary

| Unit | Purpose |
|------|---------|
| `jetson-clocks.service` | Oneshot: locks clocks to max on boot |
| `llama-server.service` | Long-running: CUDA LLM inference |
| `qdrant.service` | Long-running: vector DB |
| `raphael-rag.service` | Long-running: RAG orchestration |

### Future Plans

The node YAML declares two future roles—`vision-inference` and `ml-offload`—with a `vision-model` service in `on-demand` state. These are not yet deployed but represent planned expansion into computer vision workloads and offloaded ML training/inference tasks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern: retrieve relevant docs from Qdrant, then feed them to the LLM for grounded answers. |
| **LLM** | Large Language Model | The Qwen4-35B model running on llama-server for deep reasoning tasks. |
| **GPU** | Graphics Processing Unit | The Orin nvgpu accelerates CUDA-based inference, making 35B-parameter models feasible on edge hardware. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's parallel computing platform; llama.cpp uses CUDA kernels for GPU-accelerated matrix operations. |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B is an MoE model—only a subset of parameters activates per token, enabling large capacity with lower compute cost. |
| **GGUF** | GPT-Generated Unified Format | The model file format used by llama.cpp; quantized to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:44 AM EST.*
