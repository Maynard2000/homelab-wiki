# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time, so detected roles and services are empty. The defined intent remains authoritative.

---

## Configuration & Components

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned on-demand but not yet provisioned.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF split across two shards, served at port `8080` with a **65 536-token context window** — the largest context in the homelab, enabling deep multi-step reasoning.

### Power & Clock Configuration

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

### CUDA Environment

CUDA paths are exported system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Network Configuration

The node uses **Wired connection 1** on interface `eno1` with DHCP (method4: auto). A Pi-hole DHCP reservation ensures a stable IP assignment. The connection is managed via NetworkManager (`nmcli`).

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The Ansible playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard`
2. **Ethernet** configured for DHCP with Pi-hole reservation
3. **apt** cache refresh + safe upgrades
4. **Packages installed:** curl, git, htop, tmux, cmake, build-essential, python3-venv
5. **CUDA PATH** written to `/etc/profile.d/cuda.sh`
6. **Power mode** set to MAXN (mode 0)
7. **jetson-clocks.service** created and enabled
8. **Docker** started and enabled

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` for the Architect role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook first locks power/clocks (`nvpmodel -m 0`, `jetson_clocks`), then deploys the updated systemd unit for `llama-server.service` with the full model path and context size baked in.

### Port Summary

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Drift & Registration

The node is currently **not registered** (`registered: false`) in the IaC inventory and reports **unreachable** at discovery time. The defined intent (all three services enabled, roles assigned) remains the source of truth. Once the node comes back online, a discovery run should reconcile detected state against defined state and clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding responses in real data |
| **GGUF** | A file format for storing quantized language models, optimized for CPU/GPU inference with the llama.cpp runtime |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **SoC** | System on a Chip — an integrated circuit that packs a CPU, GPU, memory controller, and I/O onto a single board |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson embedded platforms |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at peak clocks |
| **nvpmodel** | NVIDIA's command-line tool for switching Jetson power modes |
| **jetson_clocks** | A Jetson utility that locks CPU, GPU, and memory clocks to their maximum frequencies for consistent performance |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **Pi-hole** | A network-level ad blocker that also acts as a DNS server; DHCP reservations here ensure stable IPs |
| **nmcli** | NetworkManager command-line interface

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:42 PM EST.*
