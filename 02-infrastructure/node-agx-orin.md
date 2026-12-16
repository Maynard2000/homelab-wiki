# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

### Hardware Summary

| Spec | Value |
|---|---|
| Model | NVIDIA Jetson AGX Orin Dev Kit |
| Architecture | aarch64 |
| SoC | NVIDIA Jetson AGX Orin |
| Accelerator | Orin (nvgpu) |
| Init system | systemd |
| Container runtime | Docker |

### Role Assignments

| Category | Roles |
|---|---|
| Active (defined) | tier-2-deep-strategist, edge-ai-worker |
| Detected (live) | *(none — node unreachable)* |
| Future (planned) | vision-inference, ml-offload |

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Loaded Model

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file (split across two shards) quantised to the **UD-IQ4_XS** format, stored under `/opt/models/UD-IQ4_XS/`.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures `jetson_clocks` runs at every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & model serving |

#### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, "Wired connection 1") configured for DHCP with a Pi-hole reservation — no static IP set locally.
- **Package installs**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **CUDA environment**: `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
- **Power mode**: `nvpmodel -m 0` applied immediately.
- **Clock lock service**: `jetson-clocks.service` deployed and enabled.
- **Docker**: started and enabled.

#### `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures `llama-server` for the tier-2 deep-strategist role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook first ensures MAXN power mode and locked clocks, then deploys the systemd unit file to `/etc/systemd/system/llama-server.service`. The unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Network Identity

The node's IP, SSH port, and FQDN are resolved from inventory variables (`${INVENTORY.agx-orin.ip}`, etc.). Ethernet is managed via NetworkManager (`nmcli`) with DHCP — the Pi-hole upstream handles address reservation.

### Drift & Reachability

As of the latest inventory snapshot (`2026-12-03T13:50:21Z`), the node reports **unreachable** at discovery time. All detected roles and services are empty; only the defined intent persists. The `registered: false` flag indicates the node has not completed its registration handshake with the IaC control plane.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to ground its answers in real data. |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantised model weights. |
| **UD-IQ4_XS** | A specific quantisation scheme (Ultra-Dense 4-bit eXtra-Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at a minor quality cost. |
| **nvpmodel** | NVIDIA's power-mode management CLI for Jetson devices; mode 0 = MAXN (all cores, max clocks). |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum frequency, disabling dynamic voltage and frequency scaling. |
| **MAXN** | Maximum Performance power mode on Jetson — enables all CPU cores and GPU at full clock speed. |
| **SoC** | System on a Chip — an integrated circuit combining CPU, GPU, memory controller, and I/O on a single die. |
| **aarch64** | 64-bit ARM architecture

---
*Curated by Raphael from Git + RAG on 2026-12-16 03:23 PM EST.*
