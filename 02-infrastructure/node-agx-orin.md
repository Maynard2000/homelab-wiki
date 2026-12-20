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

Three systemd services are defined and enabled on the node:

| Service | Port | Unit File | State |
|---|---|---|---|
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme. The model is split across two GGUF shards (`-00001-of-00002.gguf` and `-00002-of-00002.gguf`) stored at `/opt/models/UD-IQ4_XS/`. The server binds to `0.0.0.0:8080` with a **65,536-token context window**, enabling deep multi-step reasoning that the tier-1 node's smaller model cannot handle.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic frequency scaling.

These are applied both at runtime (via the tuning playbook) and persistently at boot through a dedicated `jetson-clocks.service` oneshot unit.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & llama-server deploy |

**`setup-agx-orin.yml`** performs initial provisioning:

1. Configures passwordless sudo for the `maynard` user.
2. Sets up the `eno1` Ethernet interface (`Wired connection 1`) via NetworkManager for Pi-hole DHCP reservation.
3. Applies safe apt upgrades and installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
4. Writes `/etc/profile.d/cuda.sh` to export CUDA `PATH` and `LD_LIBRARY_PATH`.
5. Sets power mode to MAXN and creates `jetson-clocks.service` for persistent clock locking.
6. Ensures Docker is started and enabled.

**`tune-agx-architect.yml`** deploys the inference stack:

1. Re-applies MAXN power mode and locked clocks.
2. Writes the `llama-server.service` systemd unit configured for the Qwen4-35B Architect role, binding to `0.0.0.0:8080` with 65,536 context.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `qdrant.service` | long-running | boot |
| `raphael-rag.service` | long-running | boot |
| `llama-server.service` | long-running | boot |
| `jetson-clocks.service` | oneshot | multi-user.target |

All services run as user `maynard`. The `llama-server` binary lives at `/opt/llama.cpp/build/bin/llama-server`.

### Drift & Reconciliation

Current state shows `drift: present` — the node is unreachable during discovery scans. The `defined` state in `profile_infra.yaml` is authoritative. Once the node comes back online, a discovery refresh will populate `detected` roles and services. The `tune-agx-architect.yml` playbook can be re-run idempotently to reconcile any configuration gaps.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX** | NVIDIA's product line name for high-performance embedded Jetson modules |
| **GGUF** | A file format for storing quantized large language models, optimized for CPU/GPU inference with llama.cpp |
| **GPU** | Graphics Processing Unit — a parallel processor used for AI inference acceleration |
| **gRPC** | Google Remote Procedure Call — a high-performance RPC framework used by Qdrant for fast queries |
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation |
| **LLM** | Large Language Model — an AI model trained on text to generate and reason about language |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), enabling all cores at full clock |
| **nvpmodel** | NVIDIA's command-line tool to switch Jetson power modes |
| **RAG** | Retrieval-Augmented Generation — combining a vector database with an LLM so the model can reference external knowledge |
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **UD-IQ4_XS** | An ultra-dense 4-bit quantization scheme that compresses model weights while preserving quality |
| **VM** | Virtual Memory — in Jetson context, unified memory shared between CPU and GPU |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:47 PM EST.*
