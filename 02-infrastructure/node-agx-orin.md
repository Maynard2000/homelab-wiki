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
| llama-server | 8080 | llama-server.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| qdrant | 6333 | qdrant.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` instance loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards. Key parameters from the tuning playbook:

| Parameter | Value |
|---|---|
| Context size | 65,536 tokens |
| Bind address | 0.0.0.0:8080 |
| Binary path | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/…00001-of-00002.gguf` |
| Service user | `maynard` |

### Power & Clock Configuration

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU cores at full clock.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-locked on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **Package installs**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH, `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- **Power mode** set to MAXN (`nvpmodel -m 0`)
- **`jetson-clocks.service`** deployed and enabled for persistent clock locking
- **Docker** started and enabled

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook configures the llama-server for the Architect (tier-2) role:

- Ensures MAXN power mode and locked clocks at runtime
- Deploys the `llama-server.service` systemd unit with the full model path, context size, and bind configuration
- Runs as user `maynard` with `become: true`

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP |

### Systemd Units

| Unit | Purpose |
|---|---|
| `llama-server.service` | CUDA inference server (Qwen4-35B) |
| `raphael-rag.service` | RAG knowledge-retrieval API |
| `qdrant.service` | Vector database engine |
| `jetson-clocks.service` | Boot-time clock lock (oneshot) |

All services use `After=network.target` and are enabled for automatic start.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line name for its Jetson embedded AI computing platforms (Advanced GPU eXplorer). |
| **aarch64** | The 64-bit ARM instruction set architecture, also known as ARMv8-A 64-bit. |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that automatically assigns IP addresses to devices on a network. |
| **Drift** | In IaC (Infrastructure as Code), the divergence between *defined* intent (what should be) and *detected* reality (what is). |
| **GGUF** | GPT-Generated Unified Format — a binary file format for storing model weights used by llama.cpp and similar inference engines. |
| **GPU** | Graphics Processing Unit — a specialized electronic circuit designed for rapid mathematical calculation, widely used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LD_LIBRARY_PATH** | An environment variable specifying additional directories where the dynamic linker searches for shared libraries at runtime. |
| **MAXN** | Maximum Power Now — the highest performance power mode on Jetson devices, unlocking all available CPU/GPU cores. |
| **nvgpu** | NVIDIA GPU — the kernel-level GPU driver interface on Jetson platforms. |
| **nvpmodel** | NVIDIA Power Model — a Jetson CLI tool for selecting predefined power/clock configurations. |
| **Pi-hole** | A network-level ad blocker that acts as a DNS sinkhole; here referenced for DHCP-reservation-based DNS management. |
| **Qdrant** | An open-source vector similarity search engine used to store

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:32 AM EST.*
