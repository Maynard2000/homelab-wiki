# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector DB for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Model path on disk: `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to maximum frequency

These run both at provisioning time and via a dedicated `jetson-clocks.service` oneshot unit that re-applies clock locks on every boot.

### Baseline Setup (setup-agx-orin.yml)

The provisioning playbook configures:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Static network** — Ethernet interface `eno1` set to DHCP (auto) under connection name "Wired connection 1", intended for Pi-hole DHCP reservation
3. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
4. **Docker** — started and enabled
5. **Baseline packages** — curl, git, htop, tmux, cmake, build-essential, python3-venv

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` with these key parameters:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65 536 tokens
- **Service user:** `maynard`

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline OS config |
| `tune-agx-architect.yml` | lab-runner | Power + llama-server deploy |

### Connectivity

The node is **not registered** in the inventory (`registered: false`) and is currently **unreachable** at discovery time. SSH access is configured via the inventory's `ssh_port` variable. Once online, it should be reachable on the same LAN segment as `maynard-Z170N-Gaming-5`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit board |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM fetches relevant documents from a vector store before answering, reducing hallucination |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like neural network inference |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and API for general-purpose GPU computing |
| **nvgpu** | NVIDIA GPU kernel driver module on Tegra/ARM platforms |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson's processor |
| **GGUF** | GPT-Generated Unified Format — llama.cpp's model file format for quantized LLM weights |
| **IQ4_XS** | A quantization scheme (importance-matrix 4-bit extra-small) that compresses model weights to reduce memory usage |
| **MAXN** | Maximum Performance power mode on Jetson — unlocks all CPU/GPU cores at full clock speed |
| **nvpmodel** | NVIDIA power-model CLI tool for switching Jetson power profiles |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory frequencies to their maximum for consistent performance |
| **systemd** | Linux init system and service manager — handles boot, service lifecycle, and dependencies |
| **oneshot** | A systemd service type that runs once and exits (used here for boot-time clock locking) |
| **Docker** | Container platform that packages applications with their dependencies into isolated runtime environments |
| **nmcli** | NetworkManager command-line interface for configuring network connections on Linux |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **Pi-hole** | Network-level ad blocker that also acts as

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:57 AM EST.*
