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

The `llama-server` instance on port **8080** serves:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a multi-part GGUF model quantized to IQ4_XS precision, split across two shards. The model runs with a **65,536-token context window** (`ctx_size: 65536`), bound to `0.0.0.0:8080` for network-wide access.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full frequency.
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

This ensures all user sessions and services can locate CUDA binaries and shared libraries without per-service configuration.

---

## Deployment & Wiring

### Network Configuration

The node uses interface **`eno1`** with a NetworkManager connection named **"Wired connection 1"**, configured for DHCP (`method4: auto`). A Pi-hole DHCP reservation ensures a stable IP assignment. The connection is set to present state with no static IP override.

### Ansible Playbooks

Two playbooks manage this node:

#### 1. `setup-agx-orin.yml` — Baseline Provisioning

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | DHCP on `eno1` via nmcli |
| Packages | apt safe upgrade + baseline CLI tools |
| CUDA | `/etc/profile.d/cuda.sh` env setup |
| Power | `nvpmodel -m 0` (MAXN mode) |
| Clocks | `jetson-clocks.service` oneshot unit |
| Docker | Ensure started and enabled |

Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.

#### 2. `tune-agx-architect.yml` — Inference Tuning

This playbook configures `llama-server` specifically for the **Architect** (tier-2 deep strategist) role:

| Variable | Value |
|---|---|
| Service user | `maynard` |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | `65536` |

The playbook first ensures MAXN power mode and locked clocks, then deploys the systemd unit for `llama-server.service` with the description: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Drift & Recovery

Since the node is currently **unreachable**, no live detection has occurred. The defined state in `profile_infra.yaml` is authoritative. Once the node comes back online, a discovery run should confirm all three services are running and the correct model is loaded. If drift persists, verify:

- Physical power and network connectivity on `eno1`
- Pi-hole DHCP reservation is active
- SSH access for user `maynard` is available

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules (Advanced GPU eXperience) |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to network devices |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized language models used by llama.cpp |
| **IQ4_XS** | A specific quantization scheme (importance-weighted 4-bit extra-small) that reduces model size while preserving quality |
| **MAXN** | Maximum Performance — the highest Jetson power mode (mode 0), unlocking all CPU/GPU cores at full clock |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:24 AM EST.*
