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
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split into two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for deep multi-step reasoning and long-document analysis.

### Power & Clock Configuration

The node runs at **MAXN power mode** (mode 0) with clocks locked to maximum via `jetson_clocks`. This is enforced at two levels:

1. **Boot-time systemd unit** (`jetson-clocks.service`) — a oneshot service that runs `/usr/bin/jetson_clocks` after `multi-user.target`, ensuring maximum performance on every boot.
2. **Ansible playbook** (`tune-agx-architect.yml`) — re-applies `nvpmodel -m 0` and `jetson_clocks` during tuning runs.

### CUDA Environment

CUDA paths are configured system-wide via `/etc/profile.d/cuda.sh`:

```bash
export PATH=/usr/local/cuda/bin${PATH:+:${PATH}}
export LD_LIBRARY_PATH=/usr/local/cuda/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}
```

This ensures all users and services can locate CUDA binaries and shared libraries without per-service configuration.

---

## Deployment & Wiring

### Network Configuration

The node's Ethernet interface (`eno1`) is configured via NetworkManager as **"Wired connection 1"** with DHCP (`method4: auto`). A Pi-hole DHCP reservation pins the IP address, ensuring stable reachability for the services above.

### Baseline Setup Playbook

The `setup-agx-orin.yml` Ansible playbook performs initial provisioning:

| Task | Detail |
|---|---|
| Sudo access | Passwordless sudo for user `maynard` |
| Network | NMCLI DHCP on `eno1` (Wired connection 1) |
| Packages | curl, git, htop, tmux, cmake, build-essential, python3-venv |
| CUDA | `/etc/profile.d/cuda.sh` for PATH + LD_LIBRARY_PATH |
| Power | `nvpmodel -m 0` (MAXN mode) |
| Clocks | `jetson-clocks.service` systemd oneshot unit |
| Docker | Started and enabled |

### Architect Tuning Playbook

The `tune-agx-architect.yml` playbook deploys the production `llama-server` systemd unit:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context:** 65,536 tokens
- **Service user:** `maynard`
- **Unit path:** `/etc/systemd/system/llama-server.service`

The playbook also re-applies MAXN power mode and locked clocks before deploying the unit, ensuring the GPU is at full performance when inference begins.

### Service Dependency Chain

```
jetson-clocks.service (oneshot, boot)
  └─ locks CPU/GPU clocks to max
llama-server.service (persistent)
  └─ binds :8080, loads Qwen4-35B-A3B
qdrant.service (persistent)
  └─ binds :6333, vector store
raphael-rag.service (persistent)
  └─ binds :8002, RAG API (queries qdrant)
```

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 6333 | qdrant | Vector similarity search |
| 8002 | raphael-rag | RAG retrieval API |
| 8080 | llama-server | LLM inference (OpenAI-compat) |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its high-performance embedded Jetson modules (Advanced GPU eXperience). |
| **ARM64 / aarch64** | A 64-bit processor architecture originally designed by ARM Holdings; the standard for mobile and embedded SoCs, now also used in servers and developer kits like the Jetson. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API that lets software tap into GPU cores for general-purpose processing (not just graphics). |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that automatically assigns IP addresses to devices. A "reservation" pins a specific IP to a device's MAC address. |
| **GGUF** | A binary file format optimized for storing and running large language models with llama.cpp; supports quantization metadata and model sharding. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed for rapid mathematical calculations, ideal for parallel workloads like AI inference. |
| **LD_LIBRARY_PATH** | An environment

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:20 AM EST.*
