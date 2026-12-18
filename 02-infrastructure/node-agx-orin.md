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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using Unsloth Dynamic IQ4_XS. The model is split across two GGUF shards stored at `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0 via `nvpmodel`) with CPU/GPU clocks locked to maximum via `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | Ethernet `eno1` via NM "Wired connection 1" (DHCP) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA env | `/etc/profile.d/cuda.sh` sets PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` + `jetson-clocks.service` |
| Docker | Started and enabled |

**2. `tune-agx-architect.yml` — Inference Tuning**

| Task | Detail |
|---|---|
| Power lock | `nvpmodel -m 0` + `jetson_clocks` (idempotent) |
| Systemd unit | Deploys `llama-server.service` to `/etc/systemd/system/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080`, context 65536 |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Architect role) |
| `qdrant.service` | Vector database |
| `raphael-rag.service` | RAG retrieval API |
| `jetson-clocks.service` | Lock clocks at boot (oneshot) |

### Connectivity Notes

- SSH access via standard port (defined in inventory).
- The node is **not yet registered** in the IaC inventory (`registered: false`).
- Ethernet interface `eno1` is configured for DHCP; a Pi-hole DHCP reservation is expected for stable addressing.
- All services bind to `0.0.0.0`, making them reachable on the local network.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive/Gaming eXperience" product line for embedded GPU computing |
| **SoC** | System on a Chip — all core computing components integrated onto a single chip |
| **GGUF** | A binary file format for storing llama.cpp models; supports quantized weights |
| **UD-IQ4_XS** | Unsloth Dynamic 4-bit quantization (extra-small variant) — compresses model weights while preserving quality |
| **RAG** | Retrieval-Augmented Generation — combining LLM inference with a vector-search knowledge base |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation |
| **nvgpu** | NVIDIA's kernel-level GPU driver module on Tegra/ARM platforms |
| **MAXN** | Maximum Performance power mode on Jetson devices (all cores/GPU at full clock) |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/EMC clocks to their maximum frequency |
| **NM / nmcli** | NetworkManager / its command-line interface for managing network connections |
| **oneshot** | A systemd service type that runs a single command then exits (used for boot-time tasks) |
| **Drift** | Discrepancy between defined intent (IaC) and detected reality (discovery scan) |
| **Tier-1 / Tier-2** | Homelab inference hierarchy — tier-1 = fast/low-latency, tier-2 = deep/high-capability |
| **aarch64** | 64-bit ARM architecture (also called ARMv8-A or ARM64) |
| **Docker** | Container runtime for packaging and running applications in isolated environments |
| **gRPC** | Google Remote Procedure Call —

---
*Curated by Raphael from Git + RAG on 2026-12-18 07:18 AM EST.*
