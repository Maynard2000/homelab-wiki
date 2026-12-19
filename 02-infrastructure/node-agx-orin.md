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
| llama-server | 8080 | `llama-server.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| qdrant | 6333 | `qdrant.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Model Configuration

The `llama-server` runs the **Qwen4-35B-A3B** model with the following parameters, deployed via the `tune-agx-architect.yml` playbook:

| Parameter | Value |
|---|---|
| Model file | `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Model path | `/opt/models/UD-IQ4_XS/` |
| Binary | `/opt/llama.cpp/build/bin/llama-server` |
| Context size | 65,536 tokens |
| Bind address | `0.0.0.0:8080` |
| Service user | `maynard` |

The model uses **UD-IQ4_XS** quantization split across two GGUF shards, enabling the 35B-parameter model to fit within the Jetson's unified memory.

### Power & Performance Tuning

The node is locked to maximum performance via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to **MAXN** (maximum performance).
2. **`jetson_clocks`** — locks CPU, GPU, and memory clocks to their maximum frequencies.

Both are applied at boot via a dedicated `jetson-clocks.service` systemd unit (Type=oneshot, `RemainAfterExit=yes`, `WantedBy=multi-user.target`).

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**`setup-agx-orin.yml`** — Baseline provisioning:

- Configures passwordless sudo for user `maynard`
- Sets up `Wired connection 1` (interface `eno1`) via DHCP for Pi-hole reservation
- Installs baseline packages: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Configures CUDA environment (`/etc/profile.d/cuda.sh`) — adds `/usr/local/cuda/bin` to PATH and `/usr/local/cuda/lib64` to LD_LIBRARY_PATH
- Sets power mode to MAXN and creates `jetson-clocks.service`
- Ensures Docker is started and enabled

**`tune-agx-architect.yml`** — Inference tuning:

- Re-applies `nvpmodel -m 0` and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit configured for the Architect role (Qwen4-35B, 65K context, bound to `0.0.0.0:8080`)

### Port Map

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG knowledge API |
| 6333 | qdrant | Vector database |

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled |
| `raphael-rag.service` | long-running | enabled |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Network

The node uses interface `eno1` with DHCP (connection name `Wired connection 1`), relying on a Pi-hole DHCP reservation for a stable IP. SSH access is configured for user `maynard` with NOPASSWD sudo.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-end Jetson module targeting edge AI and robotics workloads with ARM CPU + GPU in a unified memory architecture. |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson AGX Orin's CPU. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated computation. |
| **DHCP** | Dynamic Host Configuration Protocol; assigns IP addresses automatically (here, with a Pi-hole reservation for stability). |
| **Drift** | Mismatch between defined intent (`profile_infra.yaml`) and detected reality; signals config divergence or node unavailability. |
| **GGUF** | A model file format used by llama.cpp for storing quantized large language models. |
| **LD_LIBRARY_PATH** | Environment variable telling the dynamic linker where to find shared libraries (here, pointing to CUDA libs). |
| **MAXN** | NVIDIA Jetson power mode 0 — maximum performance, all CPU/GPU cores at full clock. |
| **nGPU** | NVIDIA GPU driver interface on Jetson platforms; the accelerator type listed in hardware specs. |
| **nvpmodel** | NVIDIA command-line tool to set Jetson power modes (fan/performance profiles). |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server; used here to assign a static IP to `agx-orin`. |
| **Qdrant** | An open-source vector similarity search engine used as the RAG knowledge store. |
| **RAG** | Retrieval-Augmented Generation; a technique that feeds retrieved documents into an LLM prompt to ground responses in known facts. |
| **SoC** |

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:58 AM EST.*
