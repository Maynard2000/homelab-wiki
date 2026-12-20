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

| Service | Port | Unit File | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The model path is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

Key inference parameters (from `tune-agx-architect.yml`):

| Parameter | Value |
|---|---|
| Context size | 65,536 tokens |
| Bind host | 0.0.0.0 |
| Bind port | 8080 |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Service user | `maynard` |

### Power & Clock Configuration

The node runs at **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied by the `tune-agx-architect.yml` playbook before deploying the inference unit.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via `nmcli` for DHCP reservation with Pi-hole
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment variables (`PATH`, `LD_LIBRARY_PATH`) in `/etc/profile.d/cuda.sh`
- Sets power mode to MAXN and creates `jetson-clocks.service` for boot-time clock locking
- Ensures Docker is started and enabled

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook deploys the production `llama-server` systemd unit for the Architect role:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Writes the full systemd unit to `/etc/systemd/system/llama-server.service`
- Configures the unit with the Qwen4-35B model path, 65K context, and `0.0.0.0:8080` binding

### Systemd Units

| Unit | Purpose | Type |
|---|---|---|
| `jetson-clocks.service` | Lock clocks at boot | oneshot |
| `llama-server.service` | CUDA inference server | long-running |
| `qdrant.service` | Vector database | long-running |
| `raphael-rag.service` | RAG API server | long-running |

### Network Ports

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP/gRPC |

### Drift & Recovery

The node currently reports `registered: false` and `detected: unreachable`. When the node comes back online, discovery will refresh the `detected` roles and services. The defined intent (all three services enabled, tier-2 roles active) remains the authoritative target. Re-running `tune-agx-architect.yml` will restore the inference configuration if needed.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXplorer). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed by ARM Holdings; the standard for mobile and embedded SoCs, now also used in servers and developer kits. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API that lets general-purpose code run on NVIDIA GPUs. |
| **Docker** | A platform for building, running, and managing containers — lightweight, isolated environments that package software with its dependencies. |
| **GGUF** | A binary file format for storing large language models, optimized for use with llama.cpp. Supports metadata, quantization info, and tensor storage. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed for parallel math, widely repurposed for AI/ML workloads. |
| **LD_LIBRARY_PATH** | An environment variable on Linux that tells the dynamic linker where to look for shared libraries at runtime. |
| **MAXN** | Maximum Power Now — the highest performance power mode on Jetson devices (`nvpmodel -m 0`), unlocking all CPU/GPU cores at full clock. |
| **nGPU** | NVIDIA GPU — the kernel-level GPU driver on Jetson platforms

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:28 AM EST.*
