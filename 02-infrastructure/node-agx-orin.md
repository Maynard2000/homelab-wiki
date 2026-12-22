# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag API — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

### Services

Three systemd-managed services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Unit File | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The **llama-server** is the primary inference endpoint, currently loaded with `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`. The model is stored at `/opt/models/UD-IQ4_XS/` and the binary lives at `/opt/llama.cpp/build/bin/llama-server`. It binds to `0.0.0.0:8080` with a context size of **65,536 tokens**, making it accessible across the network for deep reasoning requests.

**Qdrant** on port 6333 provides the vector database for semantic search, while **raphael-rag** on port 8002 serves as the API layer that orchestrates retrieval-augmented generation — combining document retrieval from Qdrant with [LLM](/06-learning/how-rag-works) inference from [llama-server](/glossary#llama-server).

### Power & Performance Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance:

- **[nvpmodel](/glossary#nvpmodel) -m 0** sets the power mode to [MAXN](/glossary#maxn) (maximum performance)
- **[jetson_clocks](/glossary#jetson-clocks)** locks CPU, [GPU](/glossary#gpu), and memory clocks to their maximum frequencies

A dedicated `jetson-clocks.service` ensures these settings persist across reboots as a oneshot systemd unit running after `multi-user.target`.

### Baseline Setup

The `setup-agx-orin.yml` playbook handles initial provisioning:

- Passwordless sudo for the `maynard` user
- Ethernet (`eno1`) configured via NetworkManager for DHCP reservation through Pi-hole
- CUDA environment variables set in `/etc/profile.d/cuda.sh` (PATH and LD_LIBRARY_PATH)
- Baseline packages installed: curl, git, htop, tmux, cmake, build-essential, python3-venv
- [Docker](/glossary#docker) service enabled and started

---

## Deployment & Wiring

### Ports

| Port | Service | Purpose |
|---|---|---|
| 8080 | llama-server | LLM inference API |
| 8002 | raphael-rag | RAG API endpoint |
| 6333 | qdrant | Vector DB queries |

### Systemd Units

| Unit | Role |
|---|---|
| `llama-server.service` | CUDA inference server (Architect) |
| `qdrant.service` | Vector database |
| `raphael-rag.service` | RAG orchestration API |
| `jetson-clocks.service` | Clock lock on boot |

### Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline provisioning & packages |
| `tune-agx-architect.yml` | Power mode, clocks, llama-server unit |

The `tune-agx-architect.yml` playbook deploys the full `llama-server.service` unit file with the Architect role configuration — model path, bind address, port, and context size — then applies MAXN power mode and locked clocks before restarting the service.

### Future Services

A **vision-model** service is planned (state: on-demand) with port and unit file still templated in the inventory, pending implementation of the vision-inference role.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **SoC** | System on a Chip — all computing components integrated onto a single circuit board |
| **GPU** | Graphics Processing Unit — parallel processor optimized for math-heavy workloads |
| **CUDA** | Compute Unified Device Architecture — NVIDIA's platform for GPU-accelerated computing |
| **RAG** | Retrieval-Augmented Generation — technique that feeds retrieved documents into an LLM to ground its answers |
| **LLM** | Large Language Model — neural network trained on text to generate and reason about language |
| **GGUF** | GPT-Generated Unified Format — file format for storing quantized LLM weights used by llama.cpp |
| **UD-IQ4_XS** | Ultra-Dense 4-bit quantization with extra-small block size — compresses model weights to reduce memory usage |
| **nvgpu** | NVIDIA GPU kernel driver — enables GPU access on Jetson Linux |
| **nvpmodel** | NVIDIA power model tool — switches the Jetson between power/performance profiles |
| **jetson_clocks** | NVIDIA utility that locks CPU/GPU/memory clocks to maximum frequency |
| **MAXN** | Maximum Performance mode 0 — highest power state on Jetson AGX Orin |
| **systemd** | Init system and service manager for Linux — handles boot, service lifecycle, and dependencies |
| **Docker** | Container platform — packages applications with dependencies into portable containers |
| **aarch64** | 64-bit ARM architecture — instruction set used by the Jetson's processor |
| **API** | Application Programming Interface — defined way for programs to communicate over the network |
| **Drift** | Mismatch between defined intent and detected reality — zero drift means everything matches |
| **oneshot** | Systemd service type that runs once and exits (used for boot-time tasks like clock locking) |
| **DHCP** | Dynamic Host Configuration Protocol — assigns IP addresses automatically on a network |
| **Pi-hole** | Network-level ad blocker that also acts as a DHCP server |
| **NetworkManager** | Linux daemon for managing network connections (nmcli is its CLI tool) |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:38 PM EST.*
