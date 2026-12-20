# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/glossary#rag)** pipeline — **Qdrant** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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
| Qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port/unit TBD via inventory variables).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to 4-bit using the UD-IQ4_XS scheme. The model is split into two GGUF shards:

- `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- `Qwen4-35B-A3B-UD-IQ4_XS-00002-of-00002.gguf`

The tune playbook (`tune-agx-architect.yml`) configures the server with:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536 tokens
- **Service user:** `maynard`

### Power & Performance Tuning

The node runs at maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clock locking persists across reboots. The tune playbook also re-applies both settings idempotently before deploying the inference unit.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS configuration |
| `tune-agx-architect.yml` | Inference tuning & llama-server deploy |

#### Baseline Setup (`setup-agx-orin.yml`)

The setup playbook performs these tasks in order:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
2. **Ethernet configuration** — sets "Wired connection 1" on interface `eno1` to DHCP (auto) for Pi-hole DNS reservation.
3. **System updates** — `apt update` + safe upgrades.
4. **Package install** — `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`.
5. **CUDA environment** — writes `/etc/profile.d/cuda.sh` exporting `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`.
6. **Power mode** — `nvpmodel -m 0` (MAXN).
7. **Clock lock service** — deploys and enables `jetson-clocks.service`.
8. **Docker** — ensures Docker daemon is started and enabled.

#### Architect Tuning (`tune-agx-architect.yml`)

The tune playbook:

1. Re-applies `nvpmodel -m 0` and `jetson_clocks` (idempotent).
2. Deploys the `llama-server.service` systemd unit with the full CUDA inference configuration for the Qwen4-35B Architect role.

### Network Ports

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (inference) | HTTP |

### Drift & Reconciliation

The `profile_infra.yaml` snapshot (2026-12-03) shows `detected: unreachable` with `drift: present`. This means discovery could not reach the node at scan time. The **defined** state (all three services enabled, roles assigned) remains the authoritative intent. Once the node is reachable again, a discovery refresh should reconcile detected state against defined state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ARM64 / aarch64** | A 64-bit processor architecture used in mobile devices, embedded systems, and servers like the Jetson. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **GGUF** | A file format for storing large language models optimized for use with llama.cpp. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed to rapidly manipulate memory for accelerating graphics and parallel computation. |
| **MAXN** | NVIDIA Jetson's maximum-performance power mode (mode 0), unlocking all CPU/GPU cores at full clock. |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface, used on Jetson platforms. |
| **Pi-hole** | A network-level ad blocker that acts as a DNS sinkhole; referenced here for DHCP reservation context. |
| **Qdrant** | An open-source vector similarity search engine used for RAG retrieval. |
| **RAG** | Retrieval-Augmented Generation — a technique that supplies a language model with relevant documents retrieved from a vector

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:18 PM EST.*
