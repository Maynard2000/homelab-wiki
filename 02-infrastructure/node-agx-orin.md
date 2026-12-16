# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Services & Ports

Three core services run on `agx-orin`, each managed by its own systemd unit:

| Service | Port | Unit | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand) but not yet provisioned.

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** from `/opt/models/UD-IQ4_XS/`. The model is a multi-part GGUF quantized file served via llama.cpp's CUDA backend. The `tune-agx-architect.yml` playbook configures the server with:

- **Context size:** 65,536 tokens
- **Bind address:** `0.0.0.0:8080`
- **Binary path:** `/opt/llama.cpp/build/bin/llama-server`
- **Service user:** `maynard`

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and `jetson_clocks` to pin CPU/GPU clocks at maximum. A dedicated `jetson-clocks.service` systemd unit re-applies these settings on every boot, ensuring the node never drops to a lower power state during inference workloads.

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- Passwordless sudo for the `maynard` user
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables set in `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH`)
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS, network, CUDA, Docker |
| `tune-agx-architect.yml` | Power mode, llama-server unit |

Both target `hosts: agx-orin` with `become: true` (root escalation).

### Systemd Units

**`llama-server.service`** — deployed by `tune-agx-architect.yml`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target
```

The unit runs the llama.cpp server binary with the Qwen4-35B model at 65k context, bound to all interfaces on port 8080.

**`jetson-clocks.service`** — deployed by `setup-agx-orin.yml`:

```ini
[Unit]
Description=Lock Jetson AGX Orin clocks to maximum performance
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/usr/bin/jetson_clocks
RemainAfterExit=yes
```

This is a oneshot service that fires at boot and stays active, ensuring clocks remain locked.

### Network & Access

- **SSH:** Standard port (defined in inventory), user `maynard` with passwordless sudo
- **Ethernet:** Interface `eno1`, managed by NetworkManager connection "Wired connection 1", DHCP with Pi-hole reservation
- **Inference API:** `0.0.0.0:8080` — accessible from any node on the lab network
- **RAG API:** Port `8002` — consumed by other nodes for knowledge retrieval
- **Qdrant:** Port `6333` — vector database, internal to the RAG pipeline

### Drift & Recovery

Since `profile_infra.yaml` shows `drift: present` with `detected: unreachable`, the node may be offline or misconfigured at discovery time. The defined intent (three services, two roles) is authoritative. To reconcile:

1. Verify network connectivity and SSH access
2. Run `setup-agx-orin.yml` to re-baseline if needed
3. Run `tune-agx-architect.yml` to restore inference configuration
4. Confirm all three systemd units are active: `systemctl status qdrant raphael-rag llama-server`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — an entire computer integrated into a single chip (CPU + GPU + memory controller + I/O) |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math, used here for AI inference acceleration |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform and programming model for GPU-accelerated computing |
| **nvgpu** | NVIDIA GPU driver/kernel module — the software layer that lets Linux talk to NVIDIA graphics hardware |
| **ARM64 / aarch64** | A 64-bit processor architecture designed for efficiency; used in mobile devices, embedded systems, and the Jetson line |
| **x86_64** | The standard 64-bit architecture of Intel/AMD desktop and server CPUs |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents from a knowledge base before answering, improving accuracy |
| **Qdrant** | An open-source vector database optimized for storing and searching high-dimensional embeddings (the "R" in RAG) |
| **GGUF** | A file format

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:11 AM EST.*
