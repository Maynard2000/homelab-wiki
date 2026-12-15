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

### Services

Three services are defined and enabled on `agx-orin`:

| Service | Port | Unit | Purpose |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | Vector database for RAG |
| raphael-rag | 8002 | `raphael-rag.service` | RAG API layer |
| llama-server | 8080 | `llama-server.service` | LLM inference (CUDA) |

A future on-demand service (`vision-model`) is planned but not yet provisioned.

### LLM Inference Stack

The `llama-server` runs the **Qwen4-35B-A3B** model quantised as `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` (split across two shards). Key parameters from the tuning playbook:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model path:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65 536 tokens
- **Service user:** `maynard`

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

1. **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active at max frequency).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum supported frequencies, eliminating dynamic scaling jitter during inference.

These are also applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) created by the baseline setup playbook.

### Baseline Setup

The `setup-agx-orin.yml` playbook provisions the node from a fresh state:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables exported in `/etc/profile.d/cuda.sh`
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service enabled and started

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Systemd Units

| Unit file | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | system boot |
| `raphael-rag.service` | long-running | system boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

The `llama-server.service` unit is deployed by the tuning playbook with `After=network.target`, ensuring the inference server starts only after networking is available. The `jetson-clocks.service` runs once at boot to lock clocks, then stays in an `active (exited)` state.

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| `setup-agx-orin.yml` | lab-runner | Baseline provisioning |
| `tune-agx-architect.yml` | lab-runner | Power/clock tuning + llama-server unit |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tuning playbook deploys the systemd unit file directly via `ansible.builtin.copy` to `/etc/systemd/system/llama-server.service`.

### Drift & Reachability

The node is currently **unreachable** at discovery time (`registered: false`, `detected: unreachable`). This means:

- No live role or service detection is occurring
- The `profile_infra.yaml` drift flag is set to `present`
- All configuration shown here reflects **defined intent**, not observed reality

When the node comes back online, a discovery run should populate the `detected` fields and clear drift if reality matches intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant documents from a vector store before answering, grounding responses in real data. |
| **SoC** | System on a Chip — all major computing components (CPU, GPU, memory controller) integrated onto a single chip. |
| **nvgpu** | NVIDIA GPU kernel driver module; the software interface that lets CUDA applications access the Jetson's GPU. |
| **MAXN** | Maximum Power Mode on Jetson devices — activates all CPU/GPU cores at their highest clock speeds for peak throughput. |
| **jetson_clocks** | NVIDIA utility that locks CPU, GPU, and EMC (memory controller) frequencies to maximum, preventing thermal/power throttling during sustained workloads. |
| **GGUF** | A quantised model file format used by llama.cpp — stores weights in reduced precision (e.g., IQ4_XS = 4-bit) to fit large models in limited VRAM. |
| **IQ4_XS** | A specific quantisation scheme (importance-matrix 4-bit, extra-small) that balances model quality against memory usage. |
| **Context size** | The maximum number of tokens (words/subwords) the model can "see" at once — 65 536

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:36 PM EST.*
