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

### Services & Ports

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model served via llama.cpp compiled with CUDA support. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full frequency.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic scaling.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The Ansible playbook performs initial provisioning:

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | Ethernet `eno1` via NM "Wired connection 1", DHCP (Pi-hole reservation) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets `PATH` + `LD_LIBRARY_PATH` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` oneshot at boot |
| Docker | Enabled and started |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the updated systemd unit to `/etc/systemd/system/llama-server.service`.

### Systemd Unit (llama-server)

The deployed unit file:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as maynard, binds 0.0.0.0:8080, ctx 65536
```

### Network & Access

- **SSH:** Standard port (defined in inventory), user `maynard` with passwordless sudo.
- **Ethernet:** Interface `eno1`, DHCP-assigned via Pi-hole reservation.
- **Inference API:** `0.0.0.0:8080` — accessible from any homelab node.
- **RAG API:** Port `8002` — consumed by other nodes for knowledge retrieval.
- **Qdrant:** Port `6333` — internal vector store access.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC (System on Chip) module designed for edge AI and robotics workloads. |
| **aarch64** | The 64-bit ARM processor architecture — as opposed to x86_64 (Intel/AMD desktop). |
| **SoC** | System on Chip — a complete computer (CPU, GPU, memory controller, I/O) integrated onto a single chip. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface, used on Tegra/Jetson platforms. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before generating an answer. |
| **GGUF** | A file format for storing quantized language models, used by llama.cpp. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **nvpmodel** | NVIDIA command-line tool to set power/clock profiles on Jetson devices. |
| **jetson_clocks** | NVIDIA utility that locks all Jetson clocks (CPU, GPU, EMC) to maximum frequency. |
| **MAXN** | Maximum Performance mode (mode 0) on Jetson — all cores active at full speed. |
| **systemd** | The init system and service manager on modern Linux; manages unit files for services. |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time tasks). |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:01 AM EST.*
