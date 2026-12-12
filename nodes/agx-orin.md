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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a 35-billion-parameter Mixture-of-Experts model quantized to IQ4_XS format). Bound to `0.0.0.0:8080` with a 65,536-token context window. This is the node's "brain" — it handles high-context deep reasoning tasks as the tier-2 deep strategist.

- **qdrant** — A vector database that stores and indexes embeddings for semantic search. Port `6333` exposes its REST API. Qdrant is the storage backbone for the RAG pipeline, holding document embeddings that the RAG service queries at inference time.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port `8002`. It retrieves relevant context from Qdrant and feeds it to the LLM, enabling knowledge-grounded responses. Recent commits show it now syncs with OtterWiki and sends deleted document paths during incremental sync, keeping the knowledge base current.

---

## Deployment & Configuration

### Ansible Playbooks

Two key playbooks manage this node:

1. **`setup-agx-orin.yml`** — Baseline provisioning:
   - Configures static IP `192.168.1.128/24` via `nmcli` on interface `eno1`
   - Sets DNS to `192.168.1.2` (Pi-hole) and `1.1.1.1`
   - Configures passwordless sudo for user `maynard`
   - Installs build tools (`cmake`, `build-essential`, `python3-venv`)
   - Sets CUDA environment variables via `/etc/profile.d/cuda.sh`
   - Locks Jetson power mode to MAXN (mode 0) and creates a `jetson-clocks.service` to lock CPU/GPU clocks at boot
   - Ensures Docker is enabled

2. **`tune-agx-architect.yml`** — Role-specific tuning:
   - Deploys the `llama-server.service` systemd unit pointing to `/opt/llama.cpp/build/bin/llama-server`
   - Sets model path to `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
   - Configures 65,536 context size, binds to `0.0.0.0:8080`
   - Re-applies MAXN power mode and `jetson_clocks`

### Data Flow

```
User Query → raphael-rag (:8002) → qdrant (:6333) [retrieve context]
                                  → llama-server (:8080) [generate response]
```

The RAG service orchestrates retrieval from Qdrant and generation via llama-server, returning grounded answers.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Meaning | Why It Matters Here |
|------------|---------|---------------------|
| **LLM** | Large Language Model | The core workload — Qwen4-35B runs on this node for deep reasoning |
| **RAG** | Retrieval-Augmented Generation | Combines vector search with LLM generation for grounded answers |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; enables accelerated inference on the Orin GPU |
| **MoE** | Mixture of Experts | Model architecture (Qwen4-35B-A3B) that activates only a subset of parameters per token, improving efficiency |
| **IQ4_XS** | Importance-weighted Quantization 4-bit Extra Small | Quantization format that compresses the 35B model to fit in GPU memory while preserving quality |
| **NVMe** | Non-Volatile Memory Express | High-speed storage protocol; the Fanxiang S501 NVMe drive holds models and data |
| **eMMC** | Embedded MultiMediaCard | Onboard flash storage (59.3 GB) used for OS boot |
| **SoC** | System on Chip | The AGX Orin integrates CPU, GPU, and memory controllers on one chip |
| **IaC** | Infrastructure as Code | Ansible playbooks define node configuration declaratively |
| **DNS** | Domain Name System | Node uses Pi-hole at `192.168.1.2` for DNS resolution |
| **PXE** | Preboot Execution Environment | Network boot protocol; relevant to homelab architecture but not active on this node |
| **KV-cache** | Key-Value Cache | In-memory cache of attention keys/values during LLM inference; the 65K context size requires significant KV-cache memory |
| **TTL** | Time to Live | Relevant for DNS and cache expiry in the RAG sync pipeline |
| **systemd** | System and Service Manager | Linux init system managing all three services as units |
| **nmcli** | Network Manager Command Line Interface | Tool used by Ansible to configure static networking |
| **MAXN** | Maximum Performance (NVIDIA power mode 0) | Locks all CPU/GPU cores at max frequency for consistent

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:32 AM EST.*
