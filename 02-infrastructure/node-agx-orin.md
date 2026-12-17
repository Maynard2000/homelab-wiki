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

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-part quantized GGUF model stored at `/opt/models/UD-IQ4_XS/`. The IQ4_XS quantization balances quality and memory footprint for the Jetson's unified memory architecture.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | llama-server systemd unit + model tuning |

#### Baseline Setup (`setup-agx-orin.yml`)

Executed as root (`become: true`). Key tasks:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet** — configures "Wired connection 1" on `eno1` via DHCP (for Pi-hole reservation)
3. **Packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — sets `nvpmodel -m 0` (MAXN)
6. **Clock lock service** — deploys `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`)
7. **Docker** — ensures Docker daemon is started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

Targets the `llama-server` service specifically:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Tasks:
1. Ensures MAXN power mode and locked clocks (`nvpmodel -m 0`, `jetson_clocks`)
2. Deploys the `llama-server.service` systemd unit to `/etc/systemd/system/llama-server.service` with CUDA inference configuration for the Qwen4-35B Architect role

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Network Notes

- Ethernet interface: `eno1`, managed by NetworkManager (`nmcli`)
- DHCP-assigned address with Pi-hole DNS reservation
- `llama-server` binds to `0.0.0.0:8080` (all interfaces)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-end Jetson module targeting edge AI workloads with unified memory |
| **aarch64** | 64-bit ARM architecture; the CPU instruction set on the Jetson |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically |
| **GGUF** | A model file format optimized for `llama.cpp` inference |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) reducing model size at slight quality cost |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0) |
| **nvpmodel** | NVIDIA CLI tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum frequency |
| **Pi-hole** | Network-level ad blocker that also serves as DNS server |
| **Qdrant** | Open-source vector similarity search engine used for RAG retrieval |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge |
| **systemd** | Linux init system and service manager |
| **oneshot** | A systemd service type that runs once and exits (vs. long-running) |
| **nmcli** | Command-line interface for NetworkManager connection management |
| **Drift** | Discrepancy between defined intent and detected reality in IaC |
| **Tier-1 / Tier-2** | Inference hierarchy: tier-1 = fast/small model, tier-2 = deep/large model |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:29 PM EST.*
