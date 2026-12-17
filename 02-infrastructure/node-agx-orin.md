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

### Loaded Model

The `llama-server` instance is configured to serve:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model file (2 shards) stored at `/opt/models/UD-IQ4_XS/`. The quantization scheme is **UD-IQ4_XS**, a 4-bit importance-weighted quantization that balances quality against the Jetson's memory constraints.

### Power & Clock Configuration

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to **MAXN** (maximum performance, all CPU/GPU cores active).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated systemd oneshot unit (`jetson-clocks.service`) ensures clock locking persists across reboots.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & llama-server deploy |

#### Baseline Setup (`setup-agx-orin.yml`)

This playbook performs initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet configuration** on interface `eno1` (connection name: "Wired connection 1") with DHCP, reserved via Pi-hole
- **Package installation**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- **Power mode** set to MAXN (`nvpmodel -m 0`)
- **Clock-lock service** created and enabled (`jetson-clocks.service`)
- **Docker** started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

This playbook configures the node specifically for its tier-2 deep-strategist role:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys a custom `llama-server.service` systemd unit with the following parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Network & Registration

The node is currently **not registered** (`registered: false`) in the homelab inventory. Its endpoint details (IP, SSH port, FQDN) are sourced from `inventory.json` via variable interpolation. The Ethernet connection is configured for DHCP with a Pi-hole reservation, meaning the IP is stable but managed externally.

### Drift & Recovery

Since the node reports `drift: present` with detected status `unreachable`, any configuration changes applied via playbooks will not be reflected in discovery until the node comes back online. The defined intent in `profile_infra.yaml` serves as the authoritative source of truth for desired state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's "Automotive-grade eXcellence" product line for embedded computing |
| **SoC** | System on a Chip — all core computing components integrated onto a single chip |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM to ground its responses |
| **GGUF** | GPT-Generated Unified Format — file format for storing llama.cpp models |
| **LLM** | Large Language Model — neural network trained on text for generation/reasoning |
| **nvgpu** | NVIDIA GPU kernel driver for Tegra/SoC platforms |
| **nvpmodel** | NVIDIA power-model CLI tool for setting Jetson performance modes |
| **jetson_clocks** | NVIDIA utility that locks all hardware clocks to maximum frequency |
| **MAXN** | Maximum Performance power mode (mode 0) on Jetson devices |
| **systemd** | Linux init system and service manager |
| **Docker** | Container platform for packaging and running applications in isolated environments |
| **Ansible** | Automation tool for configuration management and application deployment |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically |
| **Pi-hole** | Network-level ad blocker

---
*Curated by Raphael from Git + RAG on 2026-12-17 12:36 PM EST.*
