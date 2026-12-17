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

A future **vision-model** service is planned with state `on-demand` (port and unit TBD in inventory).

### Loaded Model

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a quantized GGUF model split across two shards, stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full frequency.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures `jetson_clocks` runs on every boot after `multi-user.target`.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo | Passwordless sudo for user `maynard` |
| Network | Ethernet `eno1` via NM "Wired connection 1", DHCP |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Started and enabled |

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` for the **Architect** (tier-2 deep reasoning) role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

The playbook also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the systemd unit, ensuring the hardware is at peak clocks when inference starts.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| `llama-server.service` | long-running | CUDA inference server |
| `qdrant.service` | long-running | Vector similarity store |
| `raphael-rag.service` | long-running | RAG retrieval API |
| `jetson-clocks.service` | oneshot | Lock clocks at boot |

### Drift & Reachability

The node is currently **unreachable** during automated discovery (`detected: unreachable`). All detected roles and services are empty in the canonical profile. The defined intent (three services, two roles) remains the source of truth. Once the node comes back online, discovery should confirm alignment with the defined state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive-grade eXcellence" product line for embedded GPU computing |
| **SoC** | System on a Chip — all computing components integrated onto a single chip |
| **nvgpu** | NVIDIA's kernel-level GPU driver for Tegra/Jetson platforms |
| **RAG** | Retrieval-Augmented Generation — combining LLM output with retrieved knowledge |
| **GGUF** | A quantized model file format used by llama.cpp for efficient CPU/GPU inference |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated workloads |
| **MAXN** | Maximum Power Mode — Jetson power state that unlocks all cores at full clock |
| **nvpmodel** | NVIDIA command-line tool to set Jetson power/thermal profiles |
| **jetson_clocks** | NVIDIA utility that pins all clocks to maximum, disabling dynamic scaling |
| **NM / nmcli** | NetworkManager / its CLI tool — manages network connections on Linux |
| **oneshot** | A systemd service type that runs once to completion (not a daemon) |
| **Drift** | Mismatch between defined intent (IaC) and detected reality (live state) |
| **Tier-2 deep strategist** | The node responsible for complex, multi-step reasoning (vs. fast tactical code) |
| **Edge AI worker** | A node performing AI inference at the network edge rather than in the cloud |
| **Context size (ctx_size)** | Maximum number of tokens the model can "see" in a

---
*Curated by Raphael from Git + RAG on 2026-12-17 02:14 PM EST.*
