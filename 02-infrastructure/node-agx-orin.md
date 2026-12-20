# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: present` — the node is currently **unreachable** at discovery time. The defined intent remains authoritative.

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

---

## Configuration & Components

### Services

Three systemd services are defined and enabled on `agx-orin`:

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | `6333` | `qdrant.service` | enabled |
| raphael-rag | `8002` | `raphael-rag.service` | enabled |
| llama-server | `8080` | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` instance is tuned for the **Architect** role via the `tune-agx-architect.yml` playbook:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`

The model is a two-shard GGUF; the first shard is referenced in the loaded-models status. The server binds to all interfaces so the tier-1 node and other services can reach it on the LAN.

### Power & Clock Configuration

The node runs at **maximum performance** through two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum number of active CPU/GPU cores).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking survives reboots, triggered after `multi-user.target`.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from scratch:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`)
- **Baseline packages:** curl, git, htop, tmux, cmake, build-essential, python3-venv
- **Docker** started and enabled
- **apt** cache refreshed with safe upgrades applied

---

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Full baseline provisioning |
| `tune-agx-architect.yml` | llama-server systemd unit + power tuning |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `6333` | Qdrant (vector DB) | HTTP/gRPC |
| `8002` | raphael-rag (API) | HTTP |
| `8080` | llama-server (LLM) | HTTP |

### Systemd Unit: llama-server

The `tune-agx-architect.yml` playbook deploys the unit to `/etc/systemd/system/llama-server.service`:

```ini
[Unit]
Description=llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)
After=network.target

[Service]
# Runs as maynard, invokes llama-server with model + ctx flags
```

The unit is ordered after `network.target` to ensure LAN availability before the inference server binds.

### Systemd Unit: jetson-clocks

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

This is a one-shot service — it runs once at boot and stays "active" (exit state) without holding resources.

### Network Configuration

The Ethernet interface `eno1` uses NetworkManager (`nmcli`) with DHCP. The connection is named "Wired connection 1" and is intended to receive a stable IP via Pi-hole's DHCP reservation, ensuring consistent reachability for Ansible and inference clients.

### Drift & Reachability

Current discovery shows the node as **unreachable** (`detected: []`, `status.detected: unreachable`). The `profile_infra.yaml` snapshot (2026-12-03) records drift as `present`. When the node comes back online, discovery should re-populate detected roles and service states to match the defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; contrasted with x86_64 (Intel/AMD desktop) |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses on a network |
| **GGUF** | A file format for storing quantized large language models, used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the Linux dynamic linker where to find shared libraries |
| **LLM** | Large Language Model — an AI model trained on text to generate and reason

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:50 PM EST.*
