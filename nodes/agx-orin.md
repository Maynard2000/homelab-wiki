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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA GPU acceleration. Currently serving model `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` on port 8080. This is the node's main contribution to the homelab's AI stack: a large 35B-parameter model with mixture-of-experts architecture, quantized to IQ4_XS for efficient ARM64 inference.
- **qdrant** — A vector similarity search engine on port 6333. Stores and retrieves embeddings for semantic search, enabling the RAG pipeline to find relevant context chunks.
- **raphael-rag** — The RAG (Retrieval-Augmented Generation) service on port 8002. Orchestrates the retrieval pipeline: it queries qdrant for relevant context, assembles prompts, and calls llama-server for generation. This is the end-to-end knowledge-augmented inference endpoint.

**Future service:** A `vision-model` service is planned (on-demand state) for vision inference workloads.

---

## What Is Installed & Configured

### Baseline System Setup (`setup-agx-orin.yml`)

The Ansible playbook performs the following on first provisioning:

| Task | What It Does |
|------|--------------|
| **Passwordless sudo** | Grants user `maynard` full NOPASSWD sudo via `/etc/sudoers.d/maynard` |
| **Static IP** | Sets `eno1` to 192.168.1.128/24 via NetworkManager (gateway 192.168.1.1, DNS 192.168.1.2 + 1.1.1.1) |
| **Apt upgrade** | Updates package cache and applies safe upgrades |
| **CLI packages** | Installs curl, git, htop, tmux, cmake, build-essential, python3-venv |
| **CUDA paths** | Writes `/etc/profile.d/cuda.sh` with PATH and LD_LIBRARY_PATH for `/usr/local/cuda` |
| **Power mode** | Sets Jetson to MAXN (mode 0) via `nvpmodel -m 0` for maximum performance |
| **Clock lock** | Creates `jetson-clocks.service` (oneshot, multi-user.target) to run `jetson_clocks` at boot |
| **Docker** | Ensures Docker daemon is started and enabled |

---

## How It's Wired Together

### Data Flow

```
User/Agent Request
  → raphael-rag (:8002)
    → qdrant (:6333) — retrieve relevant embeddings
    → llama-server (:8080) — generate with Qwen4-35B
  → Response with grounded context
```

### Deployment & Management

- **Provisioning:** `setup-agx-orin.yml` Ansible playbook handles first-boot configuration (networking, packages, CUDA, power, Docker).
- **Service management:** All three services run as systemd units (`llama-server.service`, `qdrant.service`, `raphael-rag.service`), enabled at boot.
- **Infrastructure as Code:** The node is registered in `profile_infra.yaml` with full endpoint, hardware, role, and service definitions. Inventory source is `~/homelab-iac/inventory.json`.
- **Performance tuning:** The `jetson-clocks.service` locks CPU/GPU clocks to maximum on every boot, ensuring consistent inference latency. Combined with `nvpmodel -m 0` (MAXN power mode), the node delivers peak ARM64 CUDA throughput.
- **Status monitoring:** Discovery confirms all services running, zero drift between defined and detected state. The loaded model is tracked in `profile_infra.yaml` status block.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 01:53 AM EST.*
