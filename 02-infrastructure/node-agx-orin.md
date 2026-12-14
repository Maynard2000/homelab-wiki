# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG pipeline** (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on the node:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port/unit TBD).

### Loaded Model

The `llama-server` instance runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** on port 8080, bound to `0.0.0.0` for network-wide access. The model path is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` and the binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets MAXN power mode (all CPU/GPU cores active)
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum supported frequencies

These are applied both at runtime (via the tune playbook) and persistently at boot via a dedicated `jetson-clocks.service` systemd unit.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started
- Safe apt upgrades applied

---

## Deployment & Wiring

### Network & Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP (vector ops) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

SSH access uses the standard port defined in inventory (`${INVENTORY.agx-orin.ssh_port}`). The node connects via wired Ethernet on interface `eno1` with a DHCP reservation managed by Pi-hole.

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | boot |
| `raphael-rag.service` | long-running | boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook with a description identifying it as the "AGX Orin Qwen4-35B Architect" role. The `jetson-clocks.service` is a oneshot unit with `RemainAfterExit=yes` that locks clocks after boot.

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power + llama-server config |

Both playbooks target `hosts: agx-orin` with `become: true`. The tune playbook sets `service_user: "maynard"` and configures context size to 65536 tokens.

### Drift & Reachability

The node is currently **unreachable** (`status.detected: unreachable`). This means:

- No live role detection is occurring
- Service states cannot be verified against defined intent
- The `drift: present` flag indicates a mismatch between declared and observed state

Once the node comes back online, discovery will repopulate the `detected` fields and drift should resolve to `none` if services match their defined configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — a complete computer (CPU, GPU, memory controller, I/O) on a single integrated circuit |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, reducing hallucination |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for general-purpose GPU computing |
| **nvgpu** | NVIDIA GPU kernel driver module on Tegra/ARM platforms |
| **MAXN** | Maximum Power Mode — Jetson's highest performance setting (mode 0), unlocking all CPU/GPU cores at full clock |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and EMC (external memory controller) clocks to maximum for consistent performance |
| **nvpmodel** | NVIDIA command-line tool to switch between predefined power modes on Jetson devices |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLM weights |
| **IQ4_XS** | A quantization scheme (importance-matrix 4-bit extra-small) that compresses model weights to ~4 bits per parameter |
| **Qdrant** | An open-source vector similarity search engine used as the RAG knowledge store |
| **llama-server** | The HTTP server binary from llama.cpp that exposes an OpenAI-compatible API for local LLM inference |
| **Drift** |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:04 PM EST.*
