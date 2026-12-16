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

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future **vision-model** service is planned (on-demand, port TBD).

### Loaded Model

The `llama-server` instance runs:

```
Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

This is a 35-billion-parameter Mixture-of-Experts model (Qwen4 family) quantised to IQ4_XS format, split across two GGUF shards. It is served at **65,536-token context** via the `tune-agx-architect.yml` playbook.

### Power & Clock Tuning

The `tune-agx-architect.yml` Ansible playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active at max frequency).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, preventing dynamic downclocking during inference.

These are applied both at boot (via a dedicated systemd oneshot unit) and re-applied by the tuning playbook.

---

## Deployment & Wiring

### Network Configuration

The baseline playbook (`setup-agx-orin.yml`) configures the primary Ethernet interface (`eno1`) via NetworkManager:

- Connection name: `Wired connection 1`
- Method: DHCP (auto) — relies on a **Pi-hole DHCP reservation** for a stable IP assignment.
- DNS: inherited from DHCP (points to Pi-hole).

Passwordless sudo is configured for the `maynard` user via `/etc/sudoers.d/maynard`.

### CUDA Environment

CUDA paths are set system-wide in `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `jetson-clocks.service` | oneshot | Boot (`multi-user.target`) |
| `llama-server.service` | long-running | Boot (after `network.target`) |
| `qdrant.service` | long-running | Boot |
| `raphael-rag.service` | long-running | Boot |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and binds to `0.0.0.0:8080`, running as user `maynard` with the binary at `/opt/llama.cpp/build/bin/llama-server`.

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline: sudo, network, apt, CUDA, power, Docker |
| `tune-agx-architect.yml` | Power lock + llama-server unit for Architect role |

### Baseline Packages

Installed via `setup-agx-orin.yml`: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`. Docker is enabled and started.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-end Jetson module with a powerful GPU designed for edge AI workloads. |
| **aarch64** | 64-bit ARM processor architecture (the CPU ISA used by the Jetson). |
| **SoC** | System on a Chip — all major components (CPU, GPU, memory controller) integrated into one package. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface for Jetson modules. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM queries a vector database for relevant context before answering. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG. |
| **MoE** | Mixture of Experts — a model architecture where only a subset of "expert" sub-networks are activated per token, reducing compute while maintaining capacity. |
| **IQ4_XS** | A quantisation format (4-bit, extra-small) that compresses model weights to save memory with minimal quality loss. |
| **GGUF** | The file format used by llama.cpp to store quantised model weights. |
| **MAXN** | Maximum Performance power mode on Jetson — all cores run at full clock speed. |
| **nvpmodel** | NVIDIA command-line tool to switch Jetson power modes. |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum, disabling dynamic frequency scaling. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **systemd** | The init system and service manager on Linux; manages boot-time and long-running processes. |
| **oneshot** | A systemd unit type for tasks that run once and exit (e.g., applying clock locks at boot). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **Pi-hole** | A network-level ad blocker that also acts as a DHCP server and DNS resolver. |
| **NetworkManager (nmcli)** | The Linux tool/service for managing network connections; `nmcli` is its CLI. |
| **Dr

---
*Curated by Raphael from Git + RAG on 2026-12-16 04:10 AM EST.*
