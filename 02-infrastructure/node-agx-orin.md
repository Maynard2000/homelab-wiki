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

A future **vision-model** service is planned (port/unit TBD, state: on-demand).

### Loaded Model

The `llama-server` instance is configured to serve:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file (split across two shards) quantised with the UD-IQ4_XS method, running at a **65,536-token context window** — the largest context in the homelab, enabling deep multi-step reasoning.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) applies `jetson_clocks` at every boot after `multi-user.target`, ensuring consistent performance across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & model serving |

#### Baseline Setup (`setup-agx-orin.yml`)

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Network configuration** — sets "Wired connection 1" on interface `eno1` to DHCP (auto), intended for Pi-hole DHCP reservation
- **System packages** — installs `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode** — applies `nvpmodel -m 0` and creates the `jetson-clocks.service` oneshot unit
- **Docker** — ensures the Docker daemon is started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

This playbook configures the inference role:

- **Power lock** — re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent)
- **Systemd unit** — deploys `/etc/systemd/system/llama-server.service` with the following key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind address | `0.0.0.0:8080` |
| Context size | 65536 |
| Service user | `maynard` |

The unit description identifies it as "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)" and starts after `network.target`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Connectivity Notes

- The node is **not registered** in the inventory (`registered: false`) and is currently **unreachable** at discovery time.
- SSH access uses the standard port defined in `inventory.json` under `INVENTORY.agx-orin.ssh_port`.
- The `llama-server` binds to `0.0.0.0`, making it accessible from any network interface — the tier-1 node and other clients reach it on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its embedded AI computing modules (Advanced GPU eXperience) |
| **SoC** | System on a Chip — all core computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimised for AI/math workloads |
| **nvgpu** | NVIDIA GPU kernel driver module for Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM prompt to ground responses in factual data |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for storing quantised model weights |
| **UD-IQ4_XS** | A quantisation method (Ultra-Dense 4-bit Extra Small) that compresses model weights to ~4 bits per parameter, reducing memory usage at minimal quality loss |
| **Context window** | The maximum number of tokens (word-pieces) the model can "see" at once — 65,536 tokens ≈ ~50,000 words |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **systemd** | The init system and service manager on Linux; manages unit files

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:25 AM EST.*
