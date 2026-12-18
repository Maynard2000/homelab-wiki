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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model in UD-IQ4_XS quantization split across two GGUF shards. The model path is `/opt/models/UD-IQ4_XS/`, and the binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Power & Performance Tuning

The node runs at **MAXN power mode** (mode 0) with locked clocks via `jetson_clocks`. This is enforced at two levels:

- **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`.
- **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs.

### Network Baseline

The `setup-agx-orin.yml` playbook configures the primary Ethernet interface (`eno1`) with DHCP ("Wired connection 1"), relying on a **Pi-hole DHCP reservation** for a stable IP assignment. Passwordless sudo is configured for the `maynard` user.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt, CUDA paths, power mode, Docker |
| `tune-agx-architect.yml` | Inference tuning: power lock, llama-server systemd unit |

**`setup-agx-orin.yml`** performs:
1. Passwordless sudo for `maynard` via `/etc/sudoers.d/maynard`
2. Ethernet DHCP config on `eno1` (connection name: "Wired connection 1")
3. Safe apt upgrades + baseline packages (curl, git, htop, tmux, cmake, build-essential, python3-venv)
4. CUDA environment variables in `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH, `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
5. `nvpmodel -m 0` for MAXN power mode
6. `jetson-clocks.service` systemd unit for clock locking at boot
7. Docker service started and enabled

**`tune-agx-architect.yml`** deploys the `llama-server.service` unit with these key parameters:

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
| 6333 | qdrant | HTTP (vector DB) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (LLM inference) |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | `multi-user.target` |
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |

### Drift & Recovery

The node currently shows `drift: present` with `detected: unreachable`. When the node comes back online, discovery will re-populate the `detected` roles and services. The RAG hits confirm that when reachable, all three services (qdrant, raphael-rag, llama-server) are observed running with the Qwen4-35B model loaded — matching the defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance ARM-based system-on-chip designed for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM processor architecture (the ARM equivalent of x86_64) |
| **SoC** | System on Chip — all major computing components integrated onto a single chip |
| **nvgpu** | NVIDIA GPU driver/kernel module for Jetson-class devices |
| **RAG** | Retrieval-Augmented Generation — a technique that feeds relevant documents to an LLM before generating a response |
| **GGUF** | A file format for storing quantized language models, optimized for llama.cpp |
| **UD-IQ4_XS** | A specific quantization scheme (4-bit importance-weighted) that reduces model size while preserving quality |
| **Qwen4-35B-A3B** | A 35-billion-parameter language model from the Qwen family, using a Mixture-of-Experts architecture with 3B active parameters |
| **Context size**

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:34 AM EST.*
