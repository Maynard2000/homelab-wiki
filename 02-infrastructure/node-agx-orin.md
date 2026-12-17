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

### Inference Model

The `llama-server` instance loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantized with UD-IQ4_XS, stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are locked on every boot as a `oneshot` service with `RemainAfterExit=yes`.

### Network

Ethernet interface `eno1` is configured via NetworkManager connection profile **"Wired connection 1"** with DHCP (method4: auto). A Pi-hole DHCP reservation is expected for stable addressing.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt, CUDA paths, power mode, Docker |
| `tune-agx-architect.yml` | Tune llama-server for Architect role |

#### `setup-agx-orin.yml` — Baseline Configuration

Runs as `maynard` with passwordless sudo. Tasks include:

1. **Sudoers** — writes `/etc/sudoers.d/maynard` with `NOPASSWD:ALL`
2. **Network** — configures `eno1` via `nmcli` for DHCP, reloads connection if changed
3. **Packages** — installs `curl`, `git`, `htmx`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — executes `nvpmodel -m 0` (MAXN)
6. **Clock lock** — deploys `jetson-clocks.service` and enables it
7. **Docker** — ensures Docker daemon is started and enabled

#### `tune-agx-architect.yml` — Architect Tuning

Targets `llama-server` specifically:

- Sets `nvpmodel -m 0` and `jetson_clocks` (idempotent)
- Deploys a systemd unit at `/etc/systemd/system/llama-server.service` with:
  - **Bind:** `0.0.0.0:8080`
  - **Context size:** 65,536 tokens
  - **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - **Service user:** `maynard`
  - **Description:** "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Registration

The node is currently **not registered** (`registered: false`) and **unreachable** at discovery time. All detected roles and services are empty in the latest snapshot. The defined intent in `profile_infra.yaml` remains the source of truth — once the node comes back online, discovery should reconcile detected state against defined state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor used for AI inference |
| **nvgpu** | NVIDIA GPU kernel driver for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — pattern combining LLM inference with vector-search knowledge retrieval |
| **GGUF** | File format for llama.cpp models; stores quantized weights and metadata |
| **UD-IQ4_XS** | Quantization scheme — 4-bit importance-weighted with extra-small grouping, reducing model size |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **systemd** | Init system and service manager for Linux; manages unit files for services |
| **oneshot** | systemd service type for tasks that run once and exit (not a long-running daemon) |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses |
| **nmcli** | NetworkManager command-line interface for configuring network connections |
| **MAXN** | Maximum performance power mode on Jetson (mode 0) — all CPU/GPU cores at max frequency |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to maximum for consistent performance |
| **nvpmodel** | NVIDIA power-model tool to select predefined power/performance profiles on Jetson |
| **Docker** | Container runtime for packaging and running applications in isolated containers |
| **Qdrant**

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:33 PM EST.*
