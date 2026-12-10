# Node Deep-Dive: agx-orin

## Overview

The **NVIDIA Jetson AGX Orin Developer Kit** (`agx-orin`) is a tier-2 edge AI node in the homelab, serving as a deep-strategist and edge-ai-worker. It runs three core services—LLM inference, vector storage, and a RAG pipeline—on ARM64 hardware with CUDA-accelerated GPU inference. The node is fully managed via Ansible playbooks from the control plane and is currently active with zero configuration drift.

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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA GPU acceleration. Currently loaded model: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a 35B-parameter Mixture-of-Experts model quantized to IQ4_XS). Exposes an OpenAI-compatible API on port 8080.
- **qdrant** — Vector database for storing and querying embeddings. Provides the semantic search backbone that the RAG pipeline uses to retrieve relevant context. Listens on port 6333.
- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service. Orchestrates document ingestion, embedding, and context-augmented prompting against qdrant and llama-server. Listens on port 8002.

**Future service (planned, not yet deployed):**

- **vision-model** — On-demand vision inference service (state: `on-demand`). Will support the `vision-inference` and `ml-offload` roles.

---

## Deployment & Configuration

### Ansible Playbook: `setup-agx-orin.yml`

The node is provisioned via a dedicated Ansible playbook targeting `hosts: agx-orin` with `become: true`. Key tasks:

- **Network configuration** — Static IP `192.168.1.128/24` on `eno1` via NetworkManager (`nmcli`), gateway `192.168.1.1`, DNS `192.168.1.2` and `1.1.1.1`.
- **Passwordless sudo** — Configured for user `maynard` via `/etc/sudoers.d/maynard`.
- **Baseline packages** — Installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **CUDA environment** — Writes `/etc/profile.d/cuda.sh` to set `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
- **Power management** — Sets `nvpmodel -m 0` (MAXN mode) and creates a `jetson-clocks.service` systemd unit to lock CPU/GPU clocks to maximum on every boot.
- **Docker** — Ensures Docker daemon is started and enabled.

### Systemd Units

| Unit | Purpose |
|------|---------|
| `llama-server.service` | LLM inference (CUDA) |
| `qdrant.service` | Vector DB |
| `raphael-rag.service` | RAG pipeline |
| `jetson-clocks.service` | Clock lock on boot |

All service units are enabled at boot and confirmed running with no drift between defined and detected state.

---

## Data Flow

```
User/Control Plane
       │
       ▼
raphael-rag (:8002) ──query──▶ qdrant (:6333)
       │                            │
       │◀── context ───────────────┘
       │
       ▼
llama-server (:8080) ──▶ Qwen4-35B-A3B (GPU)
       │
       ▼
   Response
```

1. A request arrives at **raphael-rag** on port 8002.
2. raphael-rag queries **qdrant** (port 6333) for semantically relevant document chunks.
3. Retrieved context is assembled into a prompt and sent to **llama-server** (port 8080).
4. llama-server runs inference on the Orin GPU using the loaded GGUF model and returns the completion.
5. The final response is returned to the caller.

---

## Infrastructure Profile

The node is registered in `profile_infra.yaml` with `status.drift: none`, confirming that the machine's observed state matches the operator-authored intent exactly. The inventory source is `~/homelab-iac/inventory.json`, and the node's endpoint is reachable at `192.168.1.128` on SSH port 22.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 04:37 PM EST.*
