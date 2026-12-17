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

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` service loads:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a **35-billion-parameter Mixture-of-Experts** model (Qwen4-35B-A3B) quantised to **UD-IQ4_XS** format, split across two GGUF shards. The model file lives at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### RAG Stack

- **Qdrant** (port 6333) — vector similarity search engine storing embeddings for the homelab knowledge base.
- **raphael-rag** (port 8002) — API layer that orchestrates retrieval-augmented generation, feeding context to the inference tier.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via NM "Wired connection 1", DHCP |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, multi-user.target) |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the Architect role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Key tasks:

1. **Lock hardware clocks** — runs `nvpmodel -m 0` and `jetson_clocks` to pin CPU/GPU at maximum frequency.
2. **Deploy systemd unit** — writes `/etc/systemd/system/llama-server.service` with description "llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)", ordered after `network.target`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant | HTTP/gRPC |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `jetson-clocks.service` | oneshot | Lock clocks at boot |
| `llama-server.service` | simple | CUDA inference server |
| `qdrant.service` | — | Vector DB |
| `raphael-rag.service` | — | RAG API |

### Connectivity Notes

- SSH access uses the inventory-defined `ssh_port` and `fqdn` for `agx-orin`.
- The node is **not registered** in the service registry (`registered: false`), meaning it does not self-announce to discovery.
- All services bind to `0.0.0.0`, making them reachable on the local network.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | Container runtime that packages applications with their dependencies into isolated units |
| **GGUF** | A file format for storing quantised large language models, designed for use with llama.cpp |
| **GPU** | Graphics Processing Unit — a specialised processor optimised for parallel math workloads |
| **IQ4_XS** | A quantisation scheme (4-bit with extra-small block size) that reduces model memory usage |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **MAXN** | Maximum Performance mode on Jetson devices — unlocks all CPU/GPU cores at full clock |
| **MoE** | Mixture-of-Experts — a model architecture that activates only a subset of parameters per token, improving efficiency |
| **nGPU** | NVIDIA GPU kernel driver module on Tegra/Jetson platforms |
| **NMCLI** | Command-line tool for controlling NetworkManager connections on Linux |
| **NOP

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:07 AM EST.*
