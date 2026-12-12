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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a Mixture-of-Experts architecture quantized to IQ4_XS). The model file is split across two GGUF shards (`00001-of-00002`). Bound to `0.0.0.0:8080` with a 65,536-token context window. The binary lives at `/opt/llama.cpp/build/bin/llama-server` and the model at `/opt/models/UD-IQ4_XS/`.

- **qdrant** — A vector database that stores embeddings for semantic search. It powers the RAG pipeline by providing fast approximate-nearest-neighbor lookups. Listens on port `6333`.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service. It ingests documents, chunks them, generates embeddings, and syncs vectors into Qdrant. Recent commits show it now includes **OtterWiki** in its sync scope and sends deleted document paths during incremental syncs. It also supports inline `rag_search` when verified lessons match. Listens on port `8002`.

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
   - Sets Jetson power mode to **MAXN** (mode 0) for maximum performance
   - Creates a `jetson-clocks.service` oneshot unit to lock CPU/GPU clocks at boot
   - Ensures Docker is started and enabled

2. **`tune-agx-architect.yml`** — Role-specific tuning:
   - Confirms MAXN power mode and locked clocks
   - Deploys the `llama-server.service` systemd unit configured for the Architect role with the Qwen4-35B model, 65K context, and `0.0.0.0:8080` binding

### Systemd Units

| Unit | Type | Purpose |
|------|------|---------|
| `jetson-clocks.service` | oneshot | Locks clocks to max on boot |
| `llama-server.service` | long-running | LLM inference (CUDA) |
| `qdrant.service` | long-running | Vector DB |
| `raphael-rag.service` | long-running | RAG pipeline |

### Data Flow

```
User Query → raphael-rag (:8002)
                ├─ rag_search → qdrant (:6333) → relevant chunks
                └─ context + chunks → llama-server (:8080) → generated answer
```

The RAG service retrieves relevant document chunks from Qdrant, assembles them with the user's query, and sends the augmented prompt to llama-server for generation. Recent commits added incremental sync with deleted-path tracking and OtterWiki inclusion, ensuring the vector store stays current with the knowledge base.

---

## Future Plans

- **vision-inference** — On-demand vision model service (port/unit TBD via inventory variables)
- **ml-offload** — General ML workload offloading to leverage the Orin GPU

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **LLM** | Large Language Model | The core workload — Qwen4-35B runs on this node for deep reasoning tasks |
| **RAG** | Retrieval-Augmented Generation | Combines document retrieval with LLM generation; raphael-rag orchestrates this |
| **GGUF** | GPT-Generated Unified Format | The quantized model file format used by llama.cpp |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B uses MoE architecture — only a subset of parameters activate per token, enabling large models on constrained hardware |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; enables accelerated inference on the Orin GPU |
| **NVMe** | Non-Volatile Memory Express | Fast SSD interface; the Fanxiang S501 stores models and vector data |
| **eMMC** | embedded MultiMediaCard | Onboard flash storage (59.3 GB) for OS and boot |
| **IaC** | Infrastructure as Code | Ansible playbooks declaratively manage this node's entire configuration |
| **PXE** | Preboot Execution Environment | Network boot protocol used by other homelab workers (not this node) |
| **DNS** | Domain Name System | Resolved via Pi-hole at 192.168

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:03 PM EST.*
