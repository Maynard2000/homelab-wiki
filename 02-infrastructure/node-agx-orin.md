# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. [Future](/glossary#future) planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

> **Drift status:** `profile_infra.yaml` reports `drift: none` — all defined services are detected as running and match intent.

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
| Detected (live) | tier-2-deep-strategist, edge-ai-worker |
| Future (planned) | vision-inference, ml-offload |

---

## Configuration & Components

### Running Services

Three systemd services are defined, enabled, and confirmed running on `agx-orin`:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` — a 35-billion-parameter Qwen4 model using UD-IQ4_XS quantization split across two GGUF shards.

### llama-server (Architect Role)

The `tune-agx-architect.yml` playbook configures `llama-server` with these key parameters:

| Parameter | Value |
|---|---|
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind | `0.0.0.0:8080` |
| Context size | 65,536 tokens |
| Service user | `maynard` |

The playbook also locks the Jetson to **MAXN power mode** (`nvpmodel -m 0`) and applies `jetson_clocks` to pin CPU/GPU frequencies at maximum, ensuring consistent inference throughput.

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** configured on `eno1` with DHCP (connection name: "Wired connection 1") for Pi-hole DNS reservation
- **CUDA environment** exported via `/etc/profile.d/cuda.sh` (adds `/usr/local/cuda/bin` to PATH, `/usr/local/cuda/lib64` to LD_LIBRARY_PATH)
- **Power mode** set to MAXN (mode 0) with a `jetson-clocks.service` oneshot unit that re-applies clock locks on every boot
- **[Docker](/glossary#docker)** started and enabled
- **Baseline packages** installed: curl, git, htop, tmux, cmake, build-essential, python3-venv

### Future Services

A **vision-model** service is planned (port and unit defined in inventory) with state `on-demand`, meaning it will be spun up only when vision inference tasks are dispatched.

---

## Deployment & Wiring

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference (Qwen4-35B) |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector database |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | After network.target |
| `qdrant.service` | long-running | enabled on boot |
| `raphael-rag.service` | long-running | enabled on boot |
| `jetson-clocks.service` | oneshot | After multi-user.target |

The `llama-server.service` unit is deployed by the `tune-agx-architect.yml` playbook to `/etc/systemd/system/llama-server.service` with mode 0644. The `jetson-clocks.service` is deployed by `setup-agx-orin.yml` and uses `RemainAfterExit=yes` so the clock-lock state persists.

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning (network, sudo, CUDA, power, Docker) |
| `tune-agx-architect.yml` | Deploy llama-server with Architect model config |

Both playbooks target `hosts: agx-orin` with `become: true` (root escalation). The tune playbook references the service user `maynard` and the model path under `/opt/models/`.

### Drift Detection

The `profile_infra.yaml` inventory snapshot (dated 2026-12-03) confirms zero drift: all three defined services are detected as running on their expected ports, and the loaded model matches the defined GGUF shard. The future `vision-model` service is excluded from drift calculations per the `state_semantics` rules.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance ARM-based system-on-chip designed for edge AI and robotics workloads |
| **aarch64** | 64-bit ARM processor architecture (the ARM equivalent of x86_64) |
| **SoC** | System on Chip — all CPU, GPU, memory controller, and I/O integrated onto a single chip |
| **nvgpu** | NVIDIA's kernel-level GPU driver interface for Jetson devices |
| **GGUF** | A file format for storing quantized LLM weights, designed for use with llama.cpp |
| **UD-IQ4_XS** | A quantization scheme (Ultra-Dense 4-bit Extra Small) that compresses model weights to ~4 bits per parameter |
| **Qwen4-35B-A3B** | A 35-billion-parameter language model from the Qwen4 family with 3B active parameters (Mixture-of-Experts style) |
| **Context size** | The maximum number of tokens the model can "see" at once during inference (65,536

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:34 AM EST.*
