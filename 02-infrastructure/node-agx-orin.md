# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves as the homelab's **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **RAG** pipeline (Qdrant vector store + raphael-rag API), serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and CUDA capabilities.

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

Three services are defined and enabled on the node:

| Service | Port | Unit | State |
|---|---|---|---|
| qdrant | 6333 | qdrant.service | enabled |
| raphael-rag | 8002 | raphael-rag.service | enabled |
| llama-server | 8080 | llama-server.service | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` runs **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** from `/opt/models/UD-IQ4_XS/`. The model is split across two GGUF shards. The server binary lives at `/opt/llama.cpp/build/bin/llama-server` and binds to `0.0.0.0:8080` with a context size of **65,536 tokens**.

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **`nvpmodel -m 0`** — sets MAXN power mode (all CPU/GPU cores active)
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks to maximum frequency

These are applied both at provisioning time and via a dedicated `jetson-clocks.service` systemd unit that re-applies them on every boot.

### Baseline Provisioning

The `setup-agx-orin.yml` playbook handles initial node configuration:

- Passwordless sudo for user `maynard`
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables set in `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH`)
- Baseline packages installed: `curl`, `git`, `htop`, `tmux`, `cmake`, `build-essential`, `python3-venv`
- Docker service started and enabled

---

## Deployment & Wiring

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | qdrant | HTTP (vector store API) |
| 8002 | raphael-rag | HTTP (RAG API) |
| 8080 | llama-server | HTTP (OpenAI-compat API) |

### Systemd Units

| Unit | Purpose |
|---|---|
| llama-server.service | CUDA inference server (Qwen4-35B Architect) |
| qdrant.service | Vector database engine |
| raphael-rag.service | RAG retrieval API |
| jetson-clocks.service | Boot-time clock lock (oneshot) |

The `llama-server.service` unit is deployed by `tune-agx-architect.yml` and runs as user `maynard`, starting after `network.target`.

### Ansible Playbooks

| Playbook | Repo | Purpose |
|---|---|---|
| setup-agx-orin.yml | lab-runner | Baseline provisioning |
| tune-agx-architect.yml | lab-runner | Model + power tuning |

### Connectivity

The node connects via SSH on a configurable port. Its IP address is managed through a Pi-hole DHCP reservation on the `eno1` interface. The node is currently **unreachable** at discovery time (`registered: false`, `drift: present`), meaning Ansible playbooks will fail until connectivity is restored. Once online, the defined services should be verified against the `profile_infra.yaml` intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **SoC** | System on a Chip — all major computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — specialized processor optimized for parallel math workloads like AI inference |
| **nvgpu** | NVIDIA GPU — the kernel driver/module for NVIDIA graphics hardware |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM fetches relevant documents from a vector store before answering |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization (extra-small) — a compression scheme reducing model size at the cost of minor precision loss |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated general-purpose computing |
| **MAXN** | Maximum Power — the highest performance power mode on Jetson devices, enabling all CPU/GPU cores |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency for consistent peak performance |
| **nvpmodel** | NVIDIA power model tool — selects predefined power/performance profiles on Jetson hardware |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **oneshot** | A systemd service type that runs a single command and exits (used for boot-time setup tasks) |
| **DHCP** | Dynamic Host Configuration Protocol — network protocol that assigns IP addresses automatically |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server, enabling static IP reservations |
| **NetworkManager (nmcli)** | Linux network configuration tool; `nmcli` is its command-line interface |
| **aarch64** | 64-bit ARM architecture — the instruction set used by the Jetson AGX Orin |
| **Drift** | Mismatch between defined intent (what should be running) and detected state (what is actually running) |
| **Tier-1 / Tier-2** | Homelab inference hierarchy — tier-1 handles fast/short tasks, tier-2 handles deep/long-context reasoning |
| **Context size** | Maximum number of tokens (words/fragments) the model can consider in a single prompt |
| **Ansible playbook** | A YAML file defining automated configuration tasks to run on remote hosts |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:09 AM EST.*
