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

A future on-demand service is planned:

| Service | Port | Unit | State |
|---|---|---|---|
| vision-model | *(TBD)* | *(TBD)* | on-demand |

### Loaded Model

The `llama-server` instance serves:

```
:8080 → Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a two-part GGUF model stored at `/opt/models/UD-IQ4_XS/`. The quantization scheme is **UD-IQ4_XS** (Ultra-Dense 4-bit eXtreme Small), balancing quality against the Jetson's memory constraints.

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — pins CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking.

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

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & model serving |

#### Baseline Setup (`setup-agx-orin.yml`)

The baseline playbook performs these tasks in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet configuration** — sets `Wired connection 1` on interface `eno1` to DHCP (auto), reserved via Pi-hole for a stable IP
3. **System updates** — `apt update` + safe upgrades
4. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode** — applies `nvpmodel -m 0` immediately
7. **Clock lock service** — deploys and enables `jetson-clocks.service`
8. **Docker** — ensures Docker daemon is started and enabled

#### Architect Tuning (`tune-agx-architect.yml`)

This playbook configures the node specifically for the tier-2 deep strategist role:

| Variable | Value |
|---|---|
| `service_user` | `maynard` |
| `llama_bin` | `/opt/llama.cpp/build/bin/llama-server` |
| `model_path` | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| `bind_host` | `0.0.0.0` |
| `bind_port` | `8080` |
| `ctx_size` | `65536` |

Tasks:

1. **Lock power & clocks** — runs `nvpmodel -m 0` and `jetson_clocks` (idempotent)
2. **Deploy systemd unit** — writes `/etc/systemd/system/llama-server.service` with the Architect role description, binding to `0.0.0.0:8080` with 65K context

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Network Identity

The node connects via `eno1` with DHCP, relying on a **Pi-hole DHCP reservation** to maintain a consistent IP address. The FQDN and SSH port are defined in the inventory (`${INVENTORY.agx-orin.fqdn}`, `${INVENTORY.agx-orin.ssh_port}`).

### Drift & Recovery

Since the node currently reports `unreachable`, any configuration changes require the node to come back online before Ansible can converge it. The `profile_infra.yaml` defined state is authoritative — once connectivity is restored, running both playbooks will bring the node back to its intended configuration.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson modules (Advanced GPU eXperience) |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing quantized language models used by llama.cpp |
| **UD-IQ4_XS** | Ultra-Dense 4-bit eXtreme

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:55 AM EST.*
