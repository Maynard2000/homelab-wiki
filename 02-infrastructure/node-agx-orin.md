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

A future on-demand service is planned:

| Service | Port | Unit | State |
|---|---|---|---|
| vision-model | *(TBD)* | *(TBD)* | on-demand |

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-part GGUF model stored at `/opt/models/UD-IQ4_XS/`, quantized to IQ4_XS precision for efficient memory use on the Jetson's unified memory architecture.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots:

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

---

## Deployment & Wiring

### Network Configuration

The node uses interface `eno1` with a NetworkManager connection named **"Wired connection 1"**, configured for DHCP (method4: auto). A Pi-hole DHCP reservation ensures a stable IP assignment. The baseline playbook (`setup-agx-orin.yml`) manages this via `community.general.nmcli`.

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector DB (RAG store) |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference API |

### Baseline Setup Playbook

The `setup-agx-orin.yml` Ansible playbook performs initial provisioning:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet configuration** — DHCP on `eno1` with Pi-hole reservation
3. **System updates** — `apt update` + safe upgrades
4. **Package install** — curl, git, htop, tmux, cmake, build-essential, python3-venv
5. **CUDA environment** — `/etc/profile.d/cuda.sh` sets `PATH` and `LD_LIBRARY_PATH`
6. **Power mode** — `nvpmodel -m 0` (MAXN)
7. **Clock locking** — `jetson-clocks.service` systemd unit
8. **Docker** — started and enabled

### Architect Tuning Playbook

The `tune-agx-architect.yml` playbook configures `llama-server` specifically for the Architect (tier-2) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65,536 tokens |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the systemd unit, ensuring the hardware is at peak performance when inference begins.

### Systemd Unit (llama-server)

The deployed unit file:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

The service runs as user `maynard`, binds to all interfaces on port 8080, and loads the Qwen4-35B model with 65K context.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generation |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size while preserving quality |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **MAXN** | Maximum Power Now — Jetson power mode (mode 0) that unlocks all cores at full clock speed |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **nvpmodel** | NVIDIA command-line tool for switching Jetson power modes |
| **systemd** | Init system and service manager for Linux; manages unit files for services |
| **Docker** | Container platform for

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:39 AM EST.*
