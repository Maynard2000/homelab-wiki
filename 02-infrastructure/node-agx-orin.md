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

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards (`-00001-of-00002.gguf`). The model file resides at `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning that exceeds the tier-1 node's capacity.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring clocks are locked on every boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs, guaranteeing consistent performance even after manual intervention.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Static Ethernet** on `eno1` ("Wired connection 1") configured for Pi-hole DHCP reservation
- **Package installs**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- **Docker** started and enabled

---

## Deployment & Wiring

### Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Systemd Units

| Unit file | Purpose |
|---|---|
| `jetson-clocks.service` | Lock CPU/GPU clocks at boot |
| `llama-server.service` | CUDA inference server (Architect) |
| `qdrant.service` | Vector database |
| `raphael-rag.service` | RAG retrieval API |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and described as *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*. It starts after `network.target` and runs as user `maynard`.

### Ansible Playbooks

| Playbook | Role |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, packages, CUDA, Docker) |
| `tune-agx-architect.yml` | Performance tuning + llama-server deployment |

The tuning playbook targets `hosts: agx-orin` with `become: true`, sets `service_user: maynard`, and deploys the systemd unit with the model path, context size, and bind address baked in.

### Connectivity

The node is **not registered** (`registered: false`) in the current discovery cycle and is reported **unreachable**. SSH access is configured via inventory variables (`ssh_port`, `fqdn`). Once online, the three services should be reachable on their respective ports for inference, vector search, and RAG queries.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automated GPU Accelerated" product line for embedded/edge computing |
| **SoC** | System on a Chip — all CPU, GPU, and I/O integrated into one package |
| **GGUF** | A file format for storing quantized language models (used by llama.cpp) |
| **UD-IQ4_XS** | A quantization scheme compressing model weights to ~4-bit for memory efficiency |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved documents |
| **CUDA** | NVIDIA's parallel computing platform and GPU programming framework |
| **nvgpu** | NVIDIA GPU kernel driver (as opposed to discrete PCIe driver) |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0) |
| **nvpmodel** | NVIDIA command-line tool to set Jetson power mode |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum frequency |
| **systemd** | The init system and service manager on modern Linux |
| **oneshot** | A systemd service type that runs once and exits (not a daemon) |
| **Drift** | Mismatch between defined intent (IaC) and detected reality (live state) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **aarch64** | 64-bit ARM architecture (used by Jetson, phones, Apple Silicon) |
| **LD_LIBRARY_PATH** | Environment variable telling the OS where to find shared libraries |
| **Pi-hole** | Network-level ad blocker that also acts as DHCP server/DNS |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:51 PM EST.*
