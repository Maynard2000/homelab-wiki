# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — Qdrant vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Stored at `/opt/models/UD-IQ4_XS/`, the server binary lives at `/opt/llama.cpp/build/bin/llama-server`. Context window is set to **65,536 tokens**, enabling deep multi-step reasoning. The server binds to `0.0.0.0:8080` for network-wide access.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks are locked on every boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs, guaranteeing consistent performance even after manual intervention.

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`, which exports:

- `PATH` — includes `/usr/local/cuda/bin`
- `LD_LIBRARY_PATH` — includes `/usr/local/cuda/lib64`

This ensures all user sessions and services can locate CUDA binaries and shared libraries without manual setup.

---

## Deployment & Wiring

### Network Configuration

The node's Ethernet interface (`eno1`) is managed via **NetworkManager** under the connection profile "Wired connection 1". It uses DHCP (`method4: auto`) with a **Pi-hole DHCP reservation** ensuring a stable IP assignment. The Ansible playbook configures this via `community.general.nmcli` and reloads the connection if changes are detected.

### Service User

All services run under the `maynard` user account, which has passwordless sudo configured via `/etc/sudoers.d/maynard`.

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt, CUDA, power, Docker |
| `tune-agx-architect.yml` | Power lock, llama-server systemd unit deploy |

**`setup-agx-orin.yml`** performs initial provisioning:

- Configures passwordless sudo for `maynard`
- Sets up DHCP-based Ethernet on `eno1`
- Updates apt cache and applies safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Deploys CUDA environment variables
- Sets MAXN power mode and creates the `jetson-clocks.service` boot unit
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** handles inference tuning:

- Locks power mode and clocks (`nvpmodel -m 0`, `jetson_clocks`)
- Deploys the `llama-server.service` systemd unit with the Architect role configuration (Qwen4-35B, 65536 context, bind `0.0.0.0:8080`)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Drift & Recovery

Since `profile_infra.yaml` reports the node as **unreachable** with `drift: present`, the defined state (all three services enabled, Qwen4-35B loaded) represents the authoritative intent. When the node comes back online, discovery should confirm alignment. If services are not running, re-running `tune-agx-architect.yml` will redeploy the systemd unit and restore the inference configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience) |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads like AI inference |
| **gRPC** | Google Remote Procedure Call — a high-performance RPC framework; Qdrant exposes

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:14 PM EST.*
