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

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API backend |
| qdrant | 6333 | `qdrant.service` | Vector store |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The node runs **Qwen4-35B-A3B** quantised to `UD-IQ4_XS` (2-shard GGUF). The model path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

### CUDA Environment

CUDA paths are configured via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

### Power & Clock Management

The node is locked to **MAXN power mode** (mode 0) with `jetson_clocks` applied at boot via a dedicated `jetson-clocks.service` oneshot unit. This ensures maximum GPU/CPU throughput for inference workloads.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline provisioning**

| Task | Detail |
|---|---|
| Passwordless sudo | `/etc/sudoers.d/maynard` for user `maynard` |
| Network | `eno1` via NM "Wired connection 1", DHCP (Pi-hole reservation) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA PATH | `/etc/profile.d/cuda.sh` |
| Power mode | `nvpmodel -m 0` (MAXN) |
| Clock lock | `jetson-clocks.service` (oneshot, multi-user.target) |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference tuning**

| Task | Detail |
|---|---|
| Power/clocks | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Bind | `0.0.0.0:8080` |
| Context size | 65 536 tokens |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 22 | SSH | TCP |
| 6333 | Qdrant | HTTP |
| 8002 | raphael-rag | HTTP |
| 8080 | llama-server | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (multi-user.target) |
| `llama-server.service` | long-running | Boot (after network.target) |
| `qdrant.service` | long-running | Boot (enabled) |
| `raphael-rag.service` | long-running | Boot (enabled) |

### Registration Status

The node is currently marked `registered: false` in `profile_infra.yaml` and reports `detected: unreachable`. This means discovery scans cannot confirm live state. The defined intent (all three services enabled, Qwen4-35B loaded) remains the authoritative configuration target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture (contrast with x86_64 used in desktops) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **GGUF** | A file format for storing quantised large language models, used by llama.cpp |
| **IQ4_XS** | A quantisation scheme (4-bit with extra-small block size) reducing model memory footprint |
| **MAXN** | Maximum Performance power mode on Jetson devices (all cores/GPU at full clock) |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to their maximum supported frequencies |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge from a vector store |
| **Qdrant** | An open-source vector database used for storing and querying embeddings |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **oneshot** | A systemd service type that runs once and exits (used for boot-time setup tasks) |
| **NM / nmcli** | NetworkManager / its command-line interface for configuring network connections |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server |
| **Drift** | Discrepancy between defined intent (what should be) and detected state (what is) |
| **Tier-1 / Tier-2** | Homelab inference hierarchy —

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:48 AM EST.*
