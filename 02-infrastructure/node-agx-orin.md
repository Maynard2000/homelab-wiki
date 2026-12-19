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
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future on-demand service (`vision-model`) is planned but not yet provisioned.

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format. The model is split across two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

Model path: `/opt/models/UD-IQ4_XS/`

Binary path: `/opt/llama.cpp/build/bin/llama-server`

Context window is set to **65,536 tokens**, enabling deep multi-step reasoning chains.

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **nvpmodel mode 0 (MAXN)** — sets the Jetson's power envelope to its highest performance state.
2. **jetson_clocks** — locks CPU, GPU, and memory clocks to maximum frequencies.

A dedicated `jetson-clocks.service` systemd unit ensures clock locking persists across reboots (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

---

## Deployment & Wiring

### Network Configuration

The node uses a static DHCP reservation via Pi-hole for its `eno1` ethernet interface. The connection name is `Wired connection 1`, managed through NetworkManager (`nmcli`). DNS and IP are assigned by DHCP (method4: auto), with the reservation ensuring a stable address.

### Service Ports

| Port | Service | Bind |
|---|---|---|
| 6333 | Qdrant vector DB | default |
| 8002 | raphael-rag API | default |
| 8080 | llama-server | 0.0.0.0 |

The `llama-server` binds to `0.0.0.0:8080`, making it reachable from other homelab nodes for inference requests.

### Systemd Units

| Unit | Purpose |
|---|---|
| llama-server.service | CUDA inference server (Architect role) |
| qdrant.service | Vector database for RAG |
| raphael-rag.service | RAG API layer |
| jetson-clocks.service | Boot-time clock lock |
| docker.service | Container runtime |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook with `After=network.target` dependency.

### Ansible Playbooks

Two playbooks manage this node:

**`setup-agx-orin.yml`** — Baseline provisioning:
- Passwordless sudo for user `maynard`
- Ethernet DHCP reservation config
- System package updates and baseline tools (curl, git, htop, tmux, cmake, build-essential, python3-venv)
- CUDA PATH and LD_LIBRARY_PATH via `/etc/profile.d/cuda.sh`
- MAXN power mode + jetson-clocks service
- Docker enabled

**`tune-agx-architect.yml`** — Inference tuning:
- Ensures MAXN power mode and locked clocks at runtime
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65536 context, port 8080, bind 0.0.0.0)

### SSH & Access

- SSH port: defined in inventory (`${INVENTORY.agx-orin.ssh_port}`)
- Service user: `maynard`
- FQDN: defined in inventory

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and GPU programming model |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **FQDN** | Fully Qualified Domain Name — complete domain name identifying a host (e.g., `agx-orin.local`) |
| **GGUF** | GPT-Generated Unified Format — file format for storing llama.cpp models |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **MAXN** | Maximum Performance — Jetson power mode 0, unlocking all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA power-model CLI tool for setting Jetson power/performance modes |
| **RAG** | Retrieval-Augmented Generation — technique combining LLM inference with external knowledge retrieval |
| **SoC** | System on a Chip — all-in-one processor integrating CPU, GPU, memory controller, and I/O |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization (extra-small variant) — compresses model weights to ~4 bits per parameter for reduced memory use |
| **x86_64** | 64-bit Intel/AMD architecture — contrasted with the ARM64/aarch64 architecture of the Jetson |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:33 PM EST.*
