# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on the node:

| Service | Port | Unit file | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Model Configuration

The `llama-server` instance is tuned for the **Architect** role via the `tune-agx-architect.yml` Ansible playbook:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The model is a two-shard GGUF file; the first shard (`00001-of-00002`) is referenced in the loaded-models status. The server binds to all interfaces, making it reachable from other homelab nodes.

### Power & Performance Tuning

The node is locked to **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values.

Both are applied at provisioning time and reinforced by a dedicated `jetson-clocks.service` systemd unit that re-applies clock locks on every boot (`Type=oneshot`, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

### Baseline Provisioning

The `setup-agx-orin.yml` playbook handles initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`) configured via NetworkManager (`nmcli`) with DHCP, named "Wired connection 1" for Pi-hole DHCP reservation.
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to `PATH` and `/usr/local/cuda/lib64` to `LD_LIBRARY_PATH`).
- **Baseline packages**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
- **Docker** service started and enabled.
- **Safe apt upgrades** applied with a 1-hour cache validity window.

---

## Deployment & Wiring

### Network Endpoints

| Service | Port | Protocol |
|---|---|---|
| SSH | *(inventory-defined)* | TCP |
| llama-server | 8080 | HTTP |
| raphael-rag | 8002 | HTTP |
| Qdrant | 6333 | HTTP/gRPC |

The node's IP, FQDN, and SSH port are resolved from `inventory.json` at runtime. Ethernet is on interface `eno1` with DHCP addressing.

### Systemd Units

| Unit | Purpose | Type |
|---|---|---|
| `llama-server.service` | CUDA inference (Qwen4-35B) | long-running |
| `qdrant.service` | Vector database | long-running |
| `raphael-rag.service` | RAG API server | long-running |
| `jetson-clocks.service` | Boot-time clock lock | oneshot |

All long-running services are `enabled` (start on boot). The `jetson-clocks.service` fires once after `multi-user.target` and stays active.

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, power) |
| `tune-agx-architect.yml` | Deploy tuned llama-server unit for Architect role |

The `tune-agx-architect.yml` playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the systemd unit, ensuring power state is correct even if the node was rebooted outside the provisioning flow.

### Drift & Reconciliation

Current drift is **present** — discovery cannot reach the node. When connectivity is restored, a discovery run should confirm all three services are running and the Qwen4-35B model is loaded on port 8080. The `tune-agx-architect.yml` playbook is idempotent and safe to re-run for reconciliation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automated GPU eXperience" product line for embedded AI computing |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated workloads |
| **GGUF** | A binary file format for storing llama.cpp models, optimized for efficient inference |
| **GPU** | Graphics Processing Unit — a processor designed for parallel math, repurposed for AI inference |
| **nvgpu** | NVIDIA's kernel-level GPU driver module on Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to set power/clock modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with a vector-store knowledge lookup |
| **Qdrant** | An

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:31 AM EST.*
