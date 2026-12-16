# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Services & Ports

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned as on-demand, with port and unit still templated in the inventory.

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) split-GGUF model. The `tune-agx-architect.yml` playbook confirms the model path as `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` and sets context size to **65,536 tokens**.

### Key Configuration Variables (from `tune-agx-architect.yml`)

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The server binds to all interfaces on port 8080, making it reachable from other homelab nodes.

---

## Deployment & Wiring

### Baseline Setup (`setup-agx-orin.yml`)

The Ansible playbook `setup-agx-orin.yml` performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network configuration** — sets `Wired connection 1` on interface `eno1` to DHCP (auto) for Pi-hole DNS reservation
3. **System updates** — apt cache refresh + safe upgrades
4. **Package installs** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode** — sets `nvpmodel -m 0` (MAXN) for maximum performance
7. **Clock locking** — creates `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) to run `jetson_clocks` at boot
8. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` for the Architect role:

1. **Power/clocks** — re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent)
2. **Systemd unit** — deploys a fresh `llama-server.service` to `/etc/systemd/system/` with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)", ordered `After=network.target`

### Systemd Units Summary

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot + network |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

### Network & Connectivity

- **SSH port:** templated via `${INVENTORY.agx-orin.ssh_port}`
- **Ethernet interface:** `eno1`, DHCP-managed
- **Registered:** `false` in `profile_infra.yaml` — the node is not currently registered in the IaC inventory snapshot (2026-12-03)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all CPU, GPU, and I/O integrated on one chip |
| **GPU** | Graphics Processing Unit — parallel processor for AI/graphics workloads |
| **nvgpu** | NVIDIA GPU kernel driver namespace on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved documents |
| **GGUF** | File format for llama.cpp models (quantized weights + metadata) |
| **IQ4_XS** | A quantization scheme compressing model weights to ~4-bit for memory savings |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU acceleration |
| **systemd** | Linux init system and service manager |
| **oneshot** | A systemd service type that runs once and exits (used for boot tasks) |
| **MAXN** | Maximum Performance power mode on Jetson (`nvpmodel -m 0`) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU clocks to maximum frequency |
| **nvpmodel** | NVIDIA tool to switch Jetson power modes |
| **DHCP** | Dynamic Host Configuration Protocol — automatic IP assignment |
| **Pi-hole** | Network-level ad blocker that also serves as DNS server |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **drift** | Mismatch between defined intent and detected reality on a node |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:36 PM EST.*
