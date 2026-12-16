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

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future on-demand service `vision-model` is planned but not yet provisioned.

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **quantized** (IQ4_XS) variant of the Qwen4-35B-A3B model, split across two GGUF shards. The model path on disk is `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot:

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

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all user sessions and services can locate CUDA binaries and shared libraries without per-service configuration.

---

## Deployment & Wiring

### Network Configuration

The node uses **NetworkManager** with a wired connection named `Wired connection 1` on interface `eno1`. DHCP is used (`method4: auto`), with a **Pi-hole DHCP reservation** ensuring a stable IP assignment. The setup playbook reloads the connection if settings change:

```bash
nmcli con up 'Wired connection 1'
```

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The Ansible playbook performs initial provisioning:

| Step | Action |
|---|---|
| 1 | Passwordless sudo for user `maynard` |
| 2 | Ethernet DHCP via NetworkManager |
| 3 | `apt update` + safe upgrades |
| 4 | Install CLI tools: curl, git, htop, tmux, cmake, build-essential, python3-venv |
| 5 | CUDA environment in `/etc/profile.d/` |
| 6 | Set MAXN power mode (`nvpmodel -m 0`) |
| 7 | Deploy `jetson-clocks.service` for boot persistence |
| 8 | Enable and start Docker |

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the **Architect** (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | Qwen4-35B-A3B-UD-IQ4_XS (shard 1 of 2) |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the updated systemd unit, ensuring the node is at full power when inference begins.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads like AI inference |
| **nvgpu** | NVIDIA GPU kernel driver module on Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — technique that feeds relevant documents to an LLM before generation |
| **GGUF** | GPT-Generated Unified Format — file format for quantized LLM weights used by llama.cpp |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at some quality cost |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses on a network |
| **Pi-hole** | Network-level ad blocker that also acts as a DNS server and DHCP manager |
| **MAXN** | Maximum performance power mode on Jetson devices (mode 0 in nvpmodel) |
| **nvpmodel** |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:14 PM EST.*
