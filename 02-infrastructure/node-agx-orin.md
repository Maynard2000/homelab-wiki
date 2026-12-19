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

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter model quantized to UD-IQ4_XS format, split into two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/`, and the llama.cpp binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Performance Tuning

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU/GPU/EMC frequencies to their maximum values, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

#### 1. `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial node provisioning:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via NM "Wired connection 1", DHCP |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, multi-user.target) |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Architect Role Tuning

This playbook configures `llama-server` for the tier-2 deep strategist role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` to ensure peak performance before deploying the systemd unit.

### Systemd Unit: llama-server.service

The deployed unit file (`/etc/systemd/system/llama-server.service`) is described as:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

It runs as user `maynard`, binds to all interfaces on port 8080, and serves the Qwen4-35B model with 65K context.

### Network Ports

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG API endpoint |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

### Drift & Recovery

The node currently shows `drift: present` with `detected: unreachable`. When the node comes back online, discovery will re-populate the `detected` roles and services. The RAG hits confirm that when reachable, all three services (qdrant, raphael-rag, llama-server) are observed running with the expected model loaded.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC/module for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture (also called ARM64) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | A model file format used by llama.cpp for storing quantized LLM weights |
| **UD-IQ4_XS** | A quantization scheme (4-bit importance-weighted) reducing model size while preserving quality |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with a vector-store knowledge lookup |
| **Qdrant** | An open-source vector similarity search engine used for RAG embeddings |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to set power/performance modes on Jetson devices |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to maximum for consistent performance |
| **MAXN** | Jetson power mode 0 — maximum performance (all cores and GPU at full clock) |
| **systemd** | The init system and service manager on Linux; manages unit files for daemons |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time tasks) |
| **NM / nmcli** | NetworkManager

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:13 AM EST.*
