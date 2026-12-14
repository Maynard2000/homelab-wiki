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

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full frequency.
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

### CUDA Environment

CUDA paths are configured globally via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The initial provisioning playbook performs these steps in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network configuration** — sets `Wired connection 1` on interface `eno1` to DHCP (auto) for Pi-hole DNS reservation
3. **System updates** — `apt update` + safe upgrades
4. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA PATH** — writes `/etc/profile.d/cuda.sh`
6. **Power mode** — `nvpmodel -m 0` (MAXN)
7. **Clock lock service** — deploys and enables `jetson-clocks.service`
8. **Docker** — ensures Docker daemon is started and enabled

### Architect Tuning Playbook (`tune-agx-architect.yml`)

This playbook reconfigures `llama-server` specifically for the Architect (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-...gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65536 tokens |

Key tasks:

1. **Lock power/clocks** — runs `nvpmodel -m 0` and `jetson_clocks` before deploying the service
2. **Deploy systemd unit** — writes `/etc/systemd/system/llama-server.service` with the Architect-specific configuration (CUDA inference, Qwen4-35B model, 65K context)

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (API) |
| 8080 | llama-server | HTTP (OpenAI-compat) |

### Connectivity Notes

- SSH access is managed via the inventory endpoint (address, port, FQDN from `inventory.json`)
- The node is **not registered** (`registered: false`) in the current profile snapshot, meaning it may be offline or recently decommissioned from active discovery
- Ethernet interface is `eno1`, managed by NetworkManager (`nmcli`)

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/GX" product line designation for Jetson modules targeting high-compute edge AI |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **Docker** | Container runtime that packages applications with dependencies into isolated containers |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights used by llama.cpp |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size at the cost of minor precision loss |
| **LLM** | Large Language Model — a neural network trained on text for generation and reasoning tasks |

---
*Curated by Raphael from Git + RAG on 2026-12-14 04:10 PM EST.*
