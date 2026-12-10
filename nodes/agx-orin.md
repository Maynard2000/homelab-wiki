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

- **llama-server** — Runs the primary LLM inference workload using llama.cpp with CUDA GPU acceleration. Currently loaded model: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (a 35B-parameter Mixture-of-Experts model quantized to IQ4_XS, split across two GGUF shards). Listens on port 8080 and exposes an OpenAI-compatible API for chat completions.
- **qdrant** — Vector database for storing and querying embeddings. Listens on port 6333. Used by the RAG pipeline to perform semantic similarity searches over document chunks.
- **raphael-rag** — The RAG (Retrieval-Augmented Generation) pipeline service. Listens on port 8002. Orchestrates the flow: ingest documents → embed → store in Qdrant → retrieve relevant context → augment prompts → send to llama-server for generation.

**Future service (planned, not yet deployed):**

- **vision-model** — An on-demand vision inference service (state: `on-demand`). Will handle image/multimodal tasks when invoked.

---

## Deployment & Wiring

### Ansible Provisioning

The node is provisioned via the `setup-agx-orin.yml` playbook, which performs:

1. **Network configuration** — Sets static IP `192.168.1.128/24` on `eno1` via NetworkManager (`nmcli`), with gateway `192.168.1.1` and DNS servers `192.168.1.2` + `1.1.1.1`.
2. **Passwordless sudo** — Grants `maynard` full NOPASSWD sudo via `/etc/sudoers.d/maynard`.
3. **Package installation** — Installs baseline tooling: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. **CUDA environment** — Writes `/etc/profile.d/cuda.sh` to export `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
5. **Performance tuning** — Sets Jetson power mode to MAXN (`nvpmodel -m 0`) and creates a `jetson-clocks.service` systemd unit that locks CPU/GPU clocks to maximum on every boot.
6. **Docker** — Ensures Docker daemon is started and enabled.

### Systemd Units

| Unit | Purpose |
|------|---------|
| `llama-server.service` | LLM inference on :8080 |
| `qdrant.service` | Vector DB on :6333 |
| `raphael-rag.service` | RAG pipeline on :8002 |
| `jetson-clocks.service` | Clock lock at boot (oneshot) |
| `docker.service` | Container runtime |

### Data Flow

```
User/Agent Request
       │
       ▼
raphael-rag (:8002)
       │
       ├──► qdrant (:6333) ──► semantic search
       │         │
       │         ▼
       │    relevant chunks returned
       │
       ▼
llama-server (:8080) ──► Qwen4-35B-A3B inference
       │
       ▼
Response with augmented context
```

### Infrastructure-as-Code State

The node's full state is tracked in `profile_infra.yaml` within the `homelab-iac` repository. The inventory snapshot date is **2026-12-03T13:50:21Z**. All three services show zero drift between defined intent and detected reality. The node's status is `active` across defined, detected, and future states.

---

## Recent Changes (Git Log)

Recent commits affecting the homelab tooling around this node include:

- Addition of `reset_sandbox` tool for immutable overlayroot resets (with confirmation gate)
- Hardening of `create_tool` fence/think stripping and syntax retry
- Renaming `pi4-worker-01` → `worker-01` in telemetry and inventory
- Wiring a 180s background hang-watchdog into task heartbeats and ticket engine

These changes improve operational safety and observability but do not alter the core service configuration on `agx-orin` itself.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 05:32 AM EST.*
