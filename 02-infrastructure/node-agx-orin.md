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

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file (2 shards) quantized at IQ4_XS precision, stored under `/opt/models/UD-IQ4_XS/`.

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

### Baseline Setup (`setup-agx-orin.yml`)

Key tasks executed on first provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet** configured on `eno1` ("Wired connection 1") with DHCP (auto method) for Pi-hole reservation
3. **Package install**: curl, git, htop, tmux, cmake, build-essential, python3-venv
4. **CUDA environment** exported via `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
5. **Power mode** set to MAXN (`nvpmodel -m 0`)
6. **jetson-clocks.service** deployed as a oneshot unit to lock clocks at boot
7. **Docker** enabled and started

### Architect Tuning (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect (tier-2 deep reasoning) role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the updated systemd unit to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | `multi-user.target` |
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | (system default) |
| `raphael-rag.service` | long-running | (system default) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/Gaming eXperience" product line for embedded GPU modules |
| **SoC** | System on a Chip — all computing components integrated into a single package |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | A binary file format for storing model weights used by llama.cpp and similar inference runtimes |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor precision loss |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents into an LLM's context to ground its answers |
| **Qdrant** | An open-source vector similarity search engine used to store and query embeddings |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices |
| **jetson_clocks** | A Jetson utility that locks CPU/GPU/EMC clocks to their maximum frequency for sustained performance |
| **MAXN** | The highest power mode on Jetson AGX Orin (mode 0), enabling all CPU cores and GPU at full clock |
| **aarch64** | The 64-bit ARM architecture (also called ARMv8-A or ARM64) |
| **nvgpu** | NVIDIA's kernel-mode GPU driver for Tegra/Orin platforms |
| **systemd** | The init system and service manager used by most modern Linux distributions |
| **oneshot** | A systemd unit type for tasks that run once and exit (e.g., applying clock settings) |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically; here paired with Pi-hole reservation |
| **Drift** | A

---
*Curated by Raphael from Git + RAG on 2026-12-17 09:19 AM EST.*
