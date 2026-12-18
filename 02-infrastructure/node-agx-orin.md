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

Three services are defined and enabled on the node:

| Service | Port | Unit File | State |
|---|---|---|---|
| qdrant | 6333 | `qdrant.service` | enabled |
| raphael-rag | 8002 | `raphael-rag.service` | enabled |
| llama-server | 8080 | `llama-server.service` | enabled |

A future **vision-model** service is planned (on-demand, port TBD).

### Inference Model

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf** — a 35-billion-parameter model quantized to UD-IQ4_XS format, split across two GGUF shards. The model path on disk is:

```
/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf
```

The server binds to `0.0.0.0:8080` with a context window of **65,536 tokens**, enabling deep multi-step reasoning across long documents.

### Power & Performance Tuning

The node is locked to **MAXN power mode** (mode 0) via `nvpmodel -m 0` and clocks are pinned to maximum with `jetson_clocks`. A dedicated systemd unit (`jetson-clocks.service`) ensures clocks are re-applied on every boot.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage this node:

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS config, packages, CUDA paths, power mode |
| `tune-agx-architect.yml` | Deploy llama-server unit for Architect role |

### Baseline Setup (`setup-agx-orin.yml`)

The baseline playbook performs:

1. **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
2. **Ethernet configuration** — `Wired connection 1` on interface `eno1` set to DHCP (auto) for Pi-hole reservation
3. **Package installation** — curl, git, htop, tmux, cmake, build-essential, python3-venv
4. **CUDA environment** — `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
5. **Power mode** — `nvpmodel -m 0` (MAXN)
6. **Clock locking** — `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`)
7. **Docker** — started and enabled

### Architect Tuning (`tune-agx-architect.yml`)

This playbook deploys the `llama-server.service` unit file to `/etc/systemd/system/llama-server.service` with:

- **Binary:** `/opt/llama.cpp/build/bin/llama-server`
- **Model:** `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **Bind:** `0.0.0.0:8080`
- **Context size:** 65,536
- **Service user:** `maynard`
- **Power:** MAXN mode + `jetson_clocks` applied before service start

The unit is ordered `After=network.target` and runs as a long-lived service.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 6333 | Qdrant (vector DB) | HTTP/gRPC |
| 8002 | raphael-rag (API) | HTTP |
| 8080 | llama-server (LLM) | HTTP |

### Drift & Recovery

Current status shows `drift: present` with `detected: unreachable`. When the node comes back online, discovery should re-populate the `detected` roles and services. The RAG knowledge hits confirm all three services were previously observed running with the correct model loaded — the defined state is the expected target.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX** | NVIDIA's product line for embedded GPU compute modules (Automotive-grade eXperience) |
| **ARM64 / aarch64** | 64-bit ARM processor architecture; the instruction set used by the Jetson's CPU |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing |
| **Docker** | Container runtime that packages applications with dependencies into isolated containers |
| **GGUF** | GPT-Generated Unified Format — a file format for storing quantized LLM weights used by llama.cpp |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math workloads |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web |
| **IQ4_XS** | Importance-weighted 4-bit extreme-small quantization — compresses model weights to ~4 bits each |
| **LLM** | Large Language Model — a neural network trained on text to generate and reason about language |
| **MAXN** | Maximum Performance power mode on Jetson devices — unlocks all CPU/GPU cores at peak clocks |
| **nGPU** | NVIDIA GPU driver interface on Tegra/SoC platforms (as opposed to discrete PCIe GPUs) |
| **nvpmodel** | NVIDIA command-line tool to set power/thermal profiles on Jetson devices |
| **Pi-hole** | Network-level ad blocker that acts as a DHCP server and DNS sinkhole |
| **Qdrant** | Open-source vector similarity search engine used for RAG retrieval

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:03 AM EST.*
