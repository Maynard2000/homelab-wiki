# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** serving as the homelab's **tier-2 deep strategist** and **edge AI worker**. It runs on ARM64 (aarch64) architecture with an integrated Orin GPU accelerator, making it the go-to node for large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the homelab's two-tier inference architecture, `agx-orin` handles deep reasoning tasks — running the **Qwen4-35B-A3B** model at 65 536-token context — while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding tasks on the GPU-rich x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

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

### Service Inventory

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

The **llama-server** instance runs the `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` model (a quantised GGUF split across two shards) at `/opt/models/UD-IQ4_XS/`. It binds to `0.0.0.0:8080` with a context window of **65 536 tokens**, making it the homelab's primary deep-reasoning endpoint.

**Qdrant** (port 6333) provides the vector database for the RAG pipeline, while **raphael-rag** (port 8002) exposes the retrieval-augmented generation API that feeds context to the inference layer.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **nvpmodel -m 0** — sets the Jetson to MAXN power mode (all CPU/GPU cores active at maximum frequency).
- **jetson_clocks** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic frequency scaling.

These are applied both at runtime (via the tune playbook) and persistently at boot (via a dedicated `jetson-clocks.service` oneshot unit).

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from a fresh state:

- Passwordless sudo for the `maynard` user
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started
- Safe apt upgrades applied

---

## Deployment & Wiring

### Systemd Units

| Unit | Purpose | Type |
|---|---|---|
| `llama-server.service` | CUDA inference server (Qwen4-35B Architect) | long-running |
| `qdrant.service` | Vector database | long-running |
| `raphael-rag.service` | RAG API server | long-running |
| `jetson-clocks.service` | Lock clocks at boot | oneshot |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook. It runs as user `maynard`, executes `/opt/llama.cpp/build/bin/llama-server`, and starts after `network.target`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector DB) | HTTP/gRPC |

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power tuning + llama-server deploy |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook sets `service_user: "maynard"` for the inference process.

### Network Configuration

Ethernet interface `eno1` is managed by NetworkManager under the connection name "Wired connection 1". It uses DHCP (method4: auto) with the expectation that Pi-hole assigns a consistent reservation. The setup playbook reloads the connection if changes are detected.

### Current Drift

The node is currently **unreachable** at discovery time (`status.detected: unreachable`). All three services show as `defined: enabled` in intent but `detected: []` in reality. Once the node comes back online, discovery should re-populate detected roles and services to match the defined state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique that feeds retrieved documents/context into an LLM prompt to improve factual accuracy |
| **GGUF** | A model file format used by llama.cpp; stores quantised weights in a single (or sharded) file |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface on Jetson platforms |
| **nvpmodel** | NVIDIA command-line tool to set power modes on Jetson devices (mode 0 = MAXN) |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum for consistent peak performance |
| **MAXN** | Maximum Performance power mode on Jetson — all cores active, no throttling |
| **aarch64** | 64-bit ARM architecture (also called ARM64); the ISA of the Jetson AGX Orin |
| **SoC** | System on a Chip — all components (CPU, GPU, memory controller, I/O) integrated on one chip |
| **systemd** | The init system and service manager on Linux; manages unit files for starting/stopping services |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time tasks) |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **Pi-hole** | Network-level ad blocker that also

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:53 AM EST.*
