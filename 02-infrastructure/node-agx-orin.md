# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65,536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), meaning it serves as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

### Services & Ports

Three services are defined and enabled on `agx-orin`:

| Service | Port | Systemd Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (port and unit TBD, state: on-demand).

### LLM Inference Stack

The `llama-server` runs the **Qwen4-35B-A3B** model quantized to UD-IQ4_XS format. Key parameters from the tuning playbook (`tune-agx-architect.yml`):

| Parameter | Value |
|---|---|
| Model file | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Model path | `/opt/models/UD-IQ4_XS/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind | `0.0.0.0:8080` |
| Service user | `maynard` |

The systemd unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"*, confirming this node's architect-tier role in the inference hierarchy.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active at max frequency)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies

These are applied both at tuning time and persisted across reboots via a dedicated `jetson-clocks.service` (see Deployment below).

---

## Deployment & Wiring

### Baseline Setup Playbook (`setup-agx-orin.yml`)

The baseline Ansible playbook provisions the node from a fresh state:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Network configuration** — Ethernet interface `eno1` set to DHCP via NetworkManager (`nmcli`), connection name "Wired connection 1", intended for Pi-hole DHCP reservation
3. **System updates** — `apt update` + safe upgrades
4. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
5. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
6. **Power mode** — `nvpmodel -m 0` (MAXN)
7. **Clock lock service** — `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`)
8. **Docker** — started and enabled

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Manual/Ansible deploy |
| `qdrant.service` | long-running | Enabled at boot |
| `raphael-rag.service` | long-running | Enabled at boot |

### Playbook Execution Order

1. `setup-agx-orin.yml` — baseline OS, network, packages, CUDA, power
2. `tune-agx-architect.yml` — deploy `llama-server.service` with model path, context size, and bind config

### Connectivity

The node is accessed via SSH (port defined in inventory). It is currently **unreachable** at discovery time (`registered: false`, `status.detected: unreachable`), meaning Ansible playbooks will fail until the node is powered on and network-connected. The defined intent in `profile_infra.yaml` remains the source of truth for desired state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line designation for high-performance Jetson modules (Advanced GPU eXperience) |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network |
| **Drift** | Discrepancy between defined (desired) state and detected (actual) state in IaC |
| **GGUF** | File format for llama.cpp models; stores quantized weights and metadata in a single file |
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled definitions |
| **IQ4_XS** | A quantization scheme (4-bit, extra-small) that reduces model size/memory at slight quality cost |
| **Jetson** | NVIDIA's embedded AI computing platform line, targeting edge inference workloads |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries |
| **MAXN** | Maximum Performance mode on Jetson devices — unlocks all CPU/GPU cores at full clock |
| **nvpmodel** | NVIDIA command-line tool to set power/performance modes on Jetson hardware |
| **nvgpu** | NVIDIA's GPU kernel driver; the accelerator type reported for Jetson devices |
| **Oneshot** | A systemd service type that runs

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:55 AM EST.*
