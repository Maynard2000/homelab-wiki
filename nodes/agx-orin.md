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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA acceleration. Currently serving the **Qwen4-35B-A3B-UD-IQ4_XS** model (a Mixture-of-Experts architecture quantized to IQ4_XS format). The model file is split across two GGUF shards at `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The server binds to `0.0.0.0:8080` with a 65,536-token context window, making it the homelab's deep-reasoning engine for high-context strategic tasks.

- **qdrant** — A vector database listening on port 6333. It stores and indexes document embeddings for semantic search. The RAG pipeline writes embeddings here, and the inference layer queries it to retrieve relevant context before generating responses.

- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service on port 8002. It orchestrates document ingestion, embedding generation, and retrieval-augmented prompting. Recent commits show it now includes **OtterWiki** in its sync scope and sends deleted document paths during incremental syncs, keeping the knowledge base current.

---

## Deployment & Configuration

### Ansible Playbooks

The node is provisioned and tuned through two primary playbooks:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Configures passwordless sudo for the `maynard` service user
- Sets a static IP (`192.168.1.128/24`, gateway `192.168.1.1`, DNS `192.168.1.2` + `1.1.1.1`) on `eno1` via NetworkManager
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Sets Jetson power mode to **MAXN** (mode 0) for maximum performance
- Creates a `jetson-clocks.service` oneshot unit to lock CPU/GPU clocks at boot
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Role-specific tuning:
- Re-confirms MAXN power mode and locked clocks
- Deploys the `llama-server.service` systemd unit configured for the Architect role with the Qwen4-35B model, 65536 context size, and `0.0.0.0:8080` binding

### Data Flow

```
User Query → raphael-rag (:8002)
                ↓
         qdrant (:6333) ← semantic search
                ↓
         relevant context chunks
                ↓
         llama-server (:8080) ← Qwen4-35B inference
                ↓
         Generated response
```

The RAG pipeline retrieves relevant documents from Qdrant, assembles them into a prompt, and sends the augmented request to llama-server for generation. Recent commits show the harness now uses a **4-phase state machine** (PLAN → VALIDATE → EXECUTE → UPDATE_STATE) for tool execution safety, with a 2-stage stall abort mechanism and ticket deduplication.

### Future Services

A **vision-model** service is planned (state: `on-demand`) for the `vision-inference` and `ml-offload` roles, though port and unit details are not yet finalized in inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|------------|-----------|---------------------|
| **RAG** | Retrieval-Augmented Generation | The core pattern on this node: retrieve relevant docs from a vector DB, then augment the LLM prompt with that context for better answers. |
| **LLM** | Large Language Model | The Qwen4-35B model running on this node is the LLM powering deep reasoning tasks. |
| **GGUF** | GPT-Generated Unified Format | The file format for llama.cpp models; the Qwen4 model is stored as sharded GGUF files. |
| **MoE** | Mixture of Experts | Qwen4-35B-A3B uses an MoE architecture where only a subset of parameters activate per token, enabling large models on constrained hardware. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform; llama-server uses CUDA for accelerated inference on the Orin GPU. |
| **NVMe** | Non-Volatile Memory Express | The fast SSD interface; the Fanxiang S501 NVMe drive holds models and data. |
| **eMMC** | Embedded MultiMediaCard | The onboard flash storage (59.3 GB) on the Jetson board. |
| **IaC** | Infrastructure as Code | The entire node is defined and managed via Ansible playbooks and YAML inventories—no manual configuration. |
| **MoE** | Mixture of Experts | The "A3B" in Qwen4-35B-A3B indicates 3B active parameters per token out of 35B total

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:45 AM EST.*
