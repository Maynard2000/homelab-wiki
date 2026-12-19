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

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards. The model file resides at:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a **65,536-token context window**, making it suitable for deep multi-step reasoning and long-document analysis.

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — pins CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated `jetson-clocks.service` systemd unit ensures clock locking persists across reboots (Type=oneshot, RemainAfterExit=yes, WantedBy=multi-user.target).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet configuration** on interface `eno1` (connection name "Wired connection 1") set to DHCP via `nmcli`, with a Pi-hole DHCP reservation for stable addressing
- **System packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment**: `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode**: `nvpmodel -m 0` (MAXN)
- **Clock locking**: deploys and enables `jetson-clocks.service`
- **Docker**: ensures the Docker daemon is started and enabled

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook configures `llama-server` for the Architect role:

- Sets `nvpmodel -m 0` and runs `jetson_clocks` (idempotent, `|| true`)
- Deploys the `llama-server.service` systemd unit to `/etc/systemd/system/llama-server.service`
- Configures the binary at `/opt/llama.cpp/build/bin/llama-server`
- Binds to `0.0.0.0:8080` with context size 65536
- Service user: `maynard`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant vector store | HTTP/gRPC |
| 8002 | raphael-rag API | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `jetson-clocks.service` | Lock clocks at boot (oneshot) |
| `llama-server.service` | CUDA inference server |
| `qdrant.service` | Vector database |
| `raphael-rag.service` | RAG API backend |

### Connectivity Notes

The node is currently **unreachable** at discovery time (`drift: present`). The defined configuration in `profile_infra.yaml` remains the authoritative source of intent. When the node comes back online, discovery should confirm all three services running and the Qwen4-35B model loaded on port 8080.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance Jetson embedded modules (Advanced GPU eXperience) |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU acceleration |
| **Docker** | Container runtime that packages applications with dependencies into portable, isolated containers |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized language models used by llama.cpp |
| **GPU** | Graphics Processing Unit — a processor optimized for parallel math workloads like neural network inference |
| **IQ4_XS** | A specific quantization scheme (importance-weighted 4-bit extra-small) reducing model size while preserving quality |
| **LLM** | Large Language Model — a neural network trained on text that can generate and reason about language |
| **MAXN** | Maximum Performance power mode on Jetson devices (mode 0), unlocking all available compute resources |
| **nGPU** | NVIDIA GPU — the integrated graphics/accelerator on the Jetson SoC |
| **nvpmodel** | NVIDIA's command-line tool for setting power modes on Jetson devices |
| **Pi-hole** | Network-level ad blocker that also serves as a DHCP server; used here for stable IP reservations |
| **Qdrant**

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:45 PM EST.*
