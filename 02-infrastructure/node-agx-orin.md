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

### Inference Model

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (Qwen4-35B-A3B) quantised to IQ4_XS format, split across two GGUF shards. It runs with a **65,536-token context window** via the `tune-agx-architect.yml` playbook.

### Power & Clock Configuration

The node is locked to **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & llama-server deploy |

#### `setup-agx-orin.yml` — Baseline Configuration

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** (`eno1`) configured via NetworkManager (`Wired connection 1`) with DHCP, reserved through Pi-hole
- **Package installs**: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` (PATH + LD_LIBRARY_PATH)
- **Power mode** set to MAXN and `jetson_clocks` service created
- **Docker** started and enabled

#### `tune-agx-architect.yml` — Architect Role Tuning

This playbook deploys the inference stack:

- **Power**: re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent)
- **llama-server systemd unit** deployed to `/etc/systemd/system/llama-server.service`

Key variables:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `qdrant.service` | long-running | boot |
| `raphael-rag.service` | long-running | boot |
| `llama-server.service` | long-running | boot |
| `jetson-clocks.service` | oneshot | multi-user.target |

### Drift & Recovery

The node is currently **unreachable** (`drift: present`). When it comes back online, discovery will re-populate the `detected` fields. The defined intent (all three services enabled, Qwen4-35B loaded) remains the target state. No manual intervention is needed beyond restoring network connectivity — Ansible playbooks are idempotent and will converge on next run.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance embedded SoC module targeting edge AI and robotics workloads |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **Drift** | Mismatch between defined intent (desired state) and detected reality (actual state) |
| **GGUF** | File format for llama.cpp models; stores weights and metadata in a single file |
| **IQ4_XS** | A quantisation scheme compressing model weights to ~4-bit for reduced memory use |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **MAXN** | Maximum Performance mode on Jetson — unlocks all CPU/GPU power budgets |
| **MoE** | Mixture-of-Experts — a model architecture that activates only a subset of parameters per token |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Tegra/Jetson platforms |
| **nvpmodel** | NVIDIA command

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:25 AM EST.*
