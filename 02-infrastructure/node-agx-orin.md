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

A future **vision-model** service is planned as on-demand (port and unit TBD in inventory).

### Inference Model

The `llama-server` service loads:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantized with UD-IQ4_XS, stored at `/opt/models/UD-IQ4_XS/`. The binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU/GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` systemd unit ensures clock locking survives reboots (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA, power |
| `tune-agx-architect.yml` | Model tuning, llama-server unit deploy |

### Baseline Setup (`setup-agx-orin.yml`)

The baseline playbook performs these tasks in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Ethernet configuration** — sets `Wired connection 1` on interface `eno1` to DHCP (auto) via `nmcli`, enabling Pi-hole DHCP reservation.
3. **System updates** — `apt update` + safe upgrades.
4. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
6. **Power mode** — runs `nvpmodel -m 0` (MAXN).
7. **Clock lock service** — deploys and enables `jetson-clocks.service`.
8. **Docker** — ensures Docker daemon is started and enabled.

### Architect Tuning (`tune-agx-architect.yml`)

This playbook re-deploys the `llama-server` systemd unit with Architect-role parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

It also re-applies `nvpmodel -m 0` and `jetson_clocks` before deploying the unit file to `/etc/systemd/system/llama-server.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

All services bind to `0.0.0.0`, making them reachable on the local network. SSH access uses the standard port 22 (configured via inventory `ssh_port`).

### Drift & Reachability

The node is currently **unregistered** (`registered: false`) and **unreachable** at discovery time. All detected roles and services are empty — only the defined intent in `profile_infra.yaml` is authoritative. Once the node comes back online, discovery should re-populate detected state and clear drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-end Jetson embedded modules (Advanced GPU eXplorer). |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **GGUF** | A binary file format for storing large language models, optimized for use with llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math workloads like neural network inference. |
| **IQ4_XS** | A quantization scheme (importance-weighted 4-bit extra-small) that compresses model weights to reduce memory usage with minimal quality loss. |
| **LD_LIBRARY_PATH** | An environment variable telling the Linux dynamic linker where to find shared libraries at runtime. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), enabling all CPU/GPU cores at full clock speed. |
| **nGPU** | NVIDIA GPU — the kernel driver namespace for Jetson's integrated graphics/compute hardware. |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices. |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents from a vector store into an LLM's context to

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:23 AM EST.*
