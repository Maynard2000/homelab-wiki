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
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service runs **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards:

- Shard 1: `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- Shard 2: `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path on disk: `/opt/models/UD-IQ4_XS/`. The server binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum CPU/GPU clocks from boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the inference service, guaranteeing peak performance whenever the role is reconfigured.

### Network Configuration

The Ethernet interface (`eno1`) is configured via NetworkManager as **"Wired connection 1"** with DHCP (`method4: auto`). A Pi-hole DHCP reservation ensures a stable IP assignment. The `llama-server` binds to `0.0.0.0:8080`, making it reachable from the rest of the network.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node hardening and tooling:

- Configures passwordless sudo for user `maynard`
- Sets up Ethernet via `nmcli` for DHCP reservation
- Runs `apt update` and safe upgrades
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Sets power mode to MAXN and creates the `jetson-clocks.service` systemd unit
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Architect Role Deployment**

This playbook deploys the inference service for the tier-2 role:

- Re-applies MAXN power mode and locked clocks
- Writes the `llama-server.service` systemd unit to `/etc/systemd/system/`
- Configures the service with:
  - Binary: `/opt/llama.cpp/build/bin/llama-server`
  - Model: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
  - Bind: `0.0.0.0:8080`
  - Context size: `65536` tokens
  - Service user: `maynard`

### Systemd Units

| Unit | Purpose | Type |
|---|---|---|
| jetson-clocks.service | Lock clocks at boot | oneshot |
| llama-server.service | CUDA inference server | long-running |
| qdrant.service | Vector database | long-running |
| raphael-rag.service | RAG API server | long-running |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`detected: unreachable`). All three services show as `enabled` in defined intent but return no detected state. The `loaded_models` field still records the Qwen4-35B shard, indicating the last known state before the node went offline. Once connectivity is restored, discovery will re-populate the `detected` fields and drift should resolve to `none`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules |
| **ARM64 / aarch64** | A 64-bit processor architecture commonly used in mobile and embedded devices; contrasted with x86_64 (desktop/server) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed for AI inference |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), unlocking all CPU/GPU cores at full clock |
| **nvg

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:32 PM EST.*
