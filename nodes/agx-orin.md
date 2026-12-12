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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a 35-billion-parameter Mixture-of-Experts model quantized to IQ4_XS format). The model is split across two GGUF shards (`00001-of-00002`). It binds to `0.0.0.0:8080` with a 65,536-token context window, making it the homelab's deep-reasoning engine for complex architectural and strategic tasks.

- **qdrant** — A vector database that stores and retrieves high-dimensional embeddings. It listens on port `6333` and serves as the semantic search backend for the RAG pipeline. When documents are synced, their text chunks are embedded into vectors and stored here for fast approximate nearest-neighbor lookups.

- **raphael-rag** — The Retrieval-Augmented Generation pipeline service on port `8002`. It orchestrates the flow: receive a query → embed it → search Qdrant for relevant document chunks → inject those chunks as context into the LLM prompt → return the augmented response. Recent commits show it now handles incremental sync (including deleted document paths), integrates OtterWiki as a sync source, and keeps `rag_search` inline when verified lessons match.

---

## Deployment & Configuration

### Ansible Playbooks

Two primary playbooks manage this node:

1. **`setup-agx-orin.yml`** — Baseline provisioning:
   - Sets static IP `192.168.1.128/24` via `nmcli` on interface `eno1`
   - Configures DNS to `192.168.1.2` (Pi-hole) and `1.1.1.1`
   - Grants passwordless sudo for user `maynard`
   - Installs build toolchain (`cmake`, `build-essential`, `python3-venv`, `git`, `curl`, `htop`, `tmux`)
   - Sets CUDA environment variables via `/etc/profile.d/cuda.sh`
   - Locks power mode to MAXN (`nvpmodel -m 0`) and creates a `jetson-clocks.service` oneshot unit to lock CPU/GPU clocks at boot
   - Ensures Docker is enabled

2. **`tune-agx-architect.yml`** — Role-specific tuning:
   - Re-confirms MAXN power mode and locked clocks
   - Deploys the `llama-server.service` systemd unit pointing to `/opt/llama.cpp/build/bin/llama-server` with the Qwen4-35B model at `/opt/models/UD-IQ4_XS/`
   - Sets context size to 65,536 tokens and binds to `0.0.0.0:8080`

### Systemd Units

| Unit | Type | Purpose |
|------|------|---------|
| `jetson-clocks.service` | oneshot | Locks clocks to max on boot |
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector DB |
| `raphael-rag.service` | long-running | RAG orchestration API |

### Data Flow

```
User Query → raphael-rag (:8002)
                ├─ Embed query → Qdrant (:6333) → top-k chunks
                └─ Chunks + prompt → llama-server (:8080) → response
```

The RAG sync pipeline runs on every commit, pushing document embeddings to Qdrant and handling incremental updates including deletions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | Combines LLM generation with retrieved document context; `raphael-rag` implements this on agx-orin |
| **LLM** | Large Language Model | The Qwen4-35B model served by llama-server for deep reasoning |
| **MoE** | Mixture of Experts | Architecture of Qwen4-35B-A3B — activates only a subset of parameters per token, enabling large models on constrained hardware |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp; the model is split into two shards |
| **IQ4_XS** | Importance-Quantized 4-bit Extra Small | Quantization scheme reducing model size while preserving quality — critical for fitting 35B params on ARM64 |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; enables accelerated inference on the Orin GPU |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the Fanxiang S501 NVMe drive holds models and data |
| **eMMC** | Embedded MultiMediaCard | Onboard flash storage (59.3 GB) — smaller than NVMe, used for OS |
| **PXE** | Preboot Execution Environment | Network boot protocol; relevant to homelab's diskless workers but not directly on agx-orin |
| **DNS** | Domain Name System | agx-orin uses Pi

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 10:57 PM EST.*
