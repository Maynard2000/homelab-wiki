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

A future **vision-model** service is planned as on-demand (port and unit TBD in inventory).

### Loaded Model

The `llama-server` instance on port 8080 serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model split across two shards, stored at `/opt/models/UD-IQ4_XS/`. The model is configured with a **65,536-token context window** for deep multi-step reasoning.

### Power & Clock Configuration

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

These are applied at boot via a dedicated `jetson-clocks.service` systemd unit (oneshot, `RemainAfterExit=yes`) and re-applied by the tuning playbook before model deployment.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Model tuning & service deploy |

#### Baseline Setup (`setup-agx-orin.yml`)

This playbook performs first-boot provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet configuration** — sets `Wired connection 1` on interface `eno1` to DHCP (auto), enabling Pi-hole DHCP reservation
- **System updates** — apt cache refresh + safe upgrades
- **Package installs** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode** — applies `nvpmodel -m 0` immediately
- **Clock lock service** — creates and enables `jetson-clocks.service`
- **Docker** — ensures Docker daemon is started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

This playbook configures the inference role:

- **Power lock** — re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent)
- **Systemd unit deploy** — writes `/etc/systemd/system/llama-server.service` with the following key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` |
| Service user | `maynard` |

The unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"* and orders after `network.target`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector store | HTTP/gRPC |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Reachability

The node is currently **unreachable** at discovery time (`status.detected: unreachable`). All detected roles and services are empty in the latest snapshot. The defined intent (three services, two roles) remains the authoritative configuration. Once the node comes back online, discovery should re-populate detected state and clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | A platform for running applications in isolated containers |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp |
| **IQ4_XS** | A specific quantization scheme (4-bit extra-small) that reduces model size with minimal quality loss |
| **Jetson** | NVIDIA's family of embedded AI computers for edge computing |
| **LLM** | Large Language Model — an AI model trained on text to generate and reason about language |
| **MAXN** | Maximum Power mode on Jetson devices; unlocks all CPU/GPU clock speeds |
| **nvgpu** | NVIDIA's GPU kernel driver, exposed on Jetson as `/dev/nvgpu*` |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server |
| **Qdrant** | An open-source vector database used for semantic search and

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:02 PM EST.*
