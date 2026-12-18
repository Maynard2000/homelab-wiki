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

The `llama-server` service loads **Qwen4-35B-A3B-UD-IQ4_XS**, a 35-billion-parameter model quantized to UD-IQ4_XS format and split across two GGUF shards (`00001-of-00002`). The model file resides at `/opt/models/UD-IQ4_XS/` and is served via the `llama.cpp` CUDA inference server binary at `/opt/llama.cpp/build/bin/llama-server`.

Key inference parameters (from the tuning playbook):

| Parameter | Value |
|---|---|
| Context size | 65,536 tokens |
| Bind address | 0.0.0.0 |
| Bind port | 8080 |
| Service user | maynard |

### Power & Performance Tuning

The node is locked to **maximum performance** via two mechanisms:

1. **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (mode 0), unlocking all CPU and GPU clocks.
2. **`jetson_clocks`** — locks CPU, GPU, and memory frequencies to their maximum supported values, preventing dynamic downclocking.

Both are applied at boot via a dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) and re-applied during the tuning playbook run.

---

## Deployment & Wiring

### Ansible Playbooks

Two playbooks manage `agx-orin`:

**1. `setup-agx-orin.yml` — Baseline Provisioning**

This playbook performs initial node configuration:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`
- **Ethernet** (`eno1`) configured via NetworkManager (`nmcli`) with DHCP, named "Wired connection 1" for Pi-hole DHCP reservation
- **Package installs**: curl, git, htop, tmux, cmake, build-essential, python3-venv
- **CUDA environment**: `/etc/profile.d/cuda.sh` exports `PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`
- **Power mode**: `nvpmodel -m 0` (MAXN)
- **Boot-time clock lock**: `jetson-clocks.service` systemd unit
- **Docker**: started and enabled

**2. `tune-agx-architect.yml` — Inference Tuning**

This playbook configures the node specifically for its Architect role:

- Re-applies MAXN power mode and `jetson_clocks`
- Deploys the `llama-server.service` systemd unit with the Qwen4-35B model path, 65,536 context size, and `0.0.0.0:8080` bind

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server (LLM inference) | HTTP |
| 8002 | raphael-rag (RAG API) | HTTP |
| 6333 | qdrant (vector store) | HTTP |

### Systemd Units

| Unit | Type | Purpose |
|---|---|---|
| llama-server.service | long-running | CUDA inference server |
| qdrant.service | long-running | Vector database |
| raphael-rag.service | long-running | RAG API backend |
| jetson-clocks.service | oneshot | Lock clocks at boot |

### Drift & Reachability

The canonical `profile_infra.yaml` shows `registered: false` and `detected: unreachable` for this node. All three services appear in the **defined** state but not in **detected**, meaning discovery has not confirmed their live status. The RAG knowledge hits (from a prior discovery cycle) show all three services running with the Qwen4-35B model loaded, confirming the defined intent matches historical reality. The node should be verified online before relying on live state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-end Jetson module targeting edge AI and robotics workloads with ARM CPU + GPU. |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's CPU. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol; assigns IP addresses automatically on a network. |
| **GGUF** | A file format for storing quantized large language models, used by `llama.cpp`. |
| **GPU** | Graphics Processing Unit; a processor optimized for parallel math, repurposed here for AI inference. |
| **IQ4_XS** | A quantization scheme (importance-weighted 4-bit) that reduces model size while preserving quality. |
| **LLM** | Large Language Model; a neural network trained on text, capable of generation and reasoning. |
| **MAXN** | Maximum Performance mode on Jetson devices (`nvpmodel -m 0`), unlocking all hardware clocks. |
| **nvgpu** | NVIDIA's GPU driver/kernel module for Jetson platforms. |
| **nmcli** | Command-line tool for controlling NetworkManager connections on Linux. |
| **Pi-hole** | A network-level ad blocker that also acts as a DNS server and DHCP manager. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:02 PM EST.*
