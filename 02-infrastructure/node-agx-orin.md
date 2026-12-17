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

This is a multi-part GGUF model file stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. A dedicated systemd oneshot unit (`jetson-clocks.service`) applies this at every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA env, power mode |
| `tune-agx-architect.yml` | llama-server systemd unit, model path, context size |

### Baseline Setup (`setup-agx-orin.yml`)

Executed with `become: true` against host `agx-orin`. Key tasks:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet** — configures "Wired connection 1" on interface `eno1` via `nmcli` (DHCP, no static IP) for Pi-hole reservation
3. **APT** — cache refresh + safe upgrades, then installs: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
4. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — runs `nvpmodel -m 0` (MAXN)
6. **jetson-clocks** — deploys and enables a oneshot systemd unit to lock clocks at boot
7. **Docker** — ensures the Docker daemon is started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

Targets `agx-orin` with `become: true`. Variables:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Tasks:

1. **Lock power/clocks** — runs `nvpmodel -m 0` and `jetson_clocks` (idempotent, `changed_when: false`)
2. **Deploy systemd unit** — writes `/etc/systemd/system/llama-server.service` with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)", ordered `After=network.target`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Registration & Connectivity

The node is currently **not registered** (`registered: false`) in the IaC inventory. Its endpoint details (IP, SSH port, FQDN) are sourced from `inventory.json` via variable interpolation. When unreachable, discovery reports empty detected roles and services — but the defined intent in `profile_infra.yaml` remains the source of truth.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all core computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM to ground its answers |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU programming |
| **systemd** | Default init system and service manager on most modern Linux distributions |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time setup tasks) |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at highest clock speeds |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and memory clocks to their maximum supported frequencies |
| **nvpmodel** | NVIDIA command-line tool to switch between predefined power modes on Jetson devices |
| **nmcli** | NetworkManager command-line interface for configuring network connections on Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:03 PM EST.*
