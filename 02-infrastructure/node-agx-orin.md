# Compute Node: agx-orin

## Purpose & Architecture

The `agx-orin` node is an **NVIDIA Jetson AGX Orin Developer Kit** running ARM64 (aarch64) with an integrated Orin GPU. It serves the homelab as the **tier-2 deep strategist** and **edge AI worker**, handling large-model inference that demands more memory bandwidth than the tier-1 x86 node can provide.

In the two-tier inference architecture, `agx-orin` runs the **Qwen4-35B-A3B** model (UD-IQ4_XS quantization, split across two GGUF shards) at 65,536-token context for deep reasoning tasks, while the tier-1 node (`maynard-Z170N-Gaming-5`) handles fast tactical code generation with a smaller 7B model. This split keeps latency-sensitive coding on the x86 box and routes complex multi-step reasoning to the Jetson's unified memory pool.

The node also hosts the **[RAG](/06-learning/how-rag-works) pipeline** — **[Qdrant](/06-learning/how-rag-works)** vector store plus the raphael-rag [API](/glossary#api) — serving as both an inference engine and a knowledge-retrieval backend. Future planned roles include **vision inference** and **ML offload**, leveraging the Jetson's camera interfaces and [CUDA](/glossary#cuda) capabilities.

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

## Configuration

### Services & Ports

Three services run on `agx-orin`, all enabled and confirmed running:

| Service | Port | Systemd Unit | State |
|---|---|---|---|
| llama-server | 8080 | `llama-server.service` | running |
| raphael-rag | 8002 | `raphael-rag.service` | running |
| qdrant | 6333 | `qdrant.service` | running |

The loaded model on port 8080 is `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`.

### LLM Inference (llama-server)

The `llama-server` binary lives at `/opt/llama.cpp/build/bin/llama-server` and is configured via the `tune-agx-architect.yml` Ansible playbook. Key parameters:

| Parameter | Value |
|---|---|
| Model path | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| Bind host | `0.0.0.0` |
| Bind port | `8080` |
| Context size | `65536` tokens |
| Service user | `maynard` |

The systemd unit description reads: *"llama.cpp CUDA Inference Server (AGX Orin Qwen4-35B Architect)"* and starts after `network.target`.

### Power & Clock Tuning

The `tune-agx-architect.yml` playbook enforces maximum performance before each deployment:

- **`nvpmodel -m 0`** — sets the Jetson power mode to MAXN (maximum performance).
- **`jetson_clocks`** — locks CPU, GPU, and memory clocks at their maximum frequencies.

A dedicated `jetson-clocks.service` (oneshot, `RemainAfterExit=yes`) ensures clocks are re-locked on every boot, installed by the `setup-agx-orin.yml` baseline playbook.

### Baseline Setup (setup-agx-orin.yml)

The initial provisioning playbook configures:

- **Passwordless sudo** for user `maynard` via `/etc/sudoers.d/maynard`.
- **Ethernet** (`eno1`, "Wired connection 1") set to DHCP via `nmcli`, intended for Pi-hole DNS reservation.
- **CUDA environment** exported in `/etc/profile.d/cuda.sh` (`PATH` and `LD_LIBRARY_PATH` for `/usr/local/cuda`).
- **Baseline packages**: curl, git, htop, tmux, cmake, build-essential, python3-venv.
- **Docker** started and enabled.
- **Safe apt upgrades** applied with a 3600-second cache [TTL](/glossary#ttl).

---

## Deployment & Wiring

### Ansible Playbooks

| Playbook | Purpose |
|---|---|
| `setup-agx-orin.yml` | Baseline OS, network, CUDA, packages |
| `tune-agx-architect.yml` | Power tuning + llama-server unit deploy |

Both target `hosts: agx-orin` with `become: true` (root escalation).

### Systemd Units

| Unit | Type | Trigger |
|---|---|---|
| `llama-server.service` | long-running | `network.target` |
| `qdrant.service` | long-running | enabled at boot |
| `raphael-rag.service` | long-running | enabled at boot |
| `jetson-clocks.service` | oneshot | `multi-user.target` |

### Network Topology

The node connects via Ethernet (`eno1`) using DHCP. The Pi-hole DHCP reservation ensures a stable IP assignment. SSH access is managed through the inventory-defined `ssh_port`. The llama-server binds to `0.0.0.0:8080`, making it reachable from other homelab nodes for inference requests.

### Drift Detection

`profile_infra.yaml` compares **defined** (operator intent) against **detected** (machine-observed) state. All three services match — no drift. The `future` entries (vision-model) are excluded from drift calculations per the schema's `state_semantics`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **AGX Orin** | NVIDIA's high-performance Jetson module targeting edge AI and robotics workloads. |
| **aarch64** | 64-bit ARM architecture; the instruction set used by the Jetson's CPU. |
| **CUDA** | NVIDIA's parallel computing platform and API for GPU-accelerated general-purpose processing. |
| **DHCP** | Dynamic Host Configuration Protocol; assigns IP addresses automatically on a network. |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) in IaC. |
| **GGUF** | A model file format used by llama.cpp for storing quantized large language models. |
| **IaC** | Infrastructure as Code; managing systems through declarative, version-controlled files. |
| **MAXN** | NVIDIA Jetson power mode 0 — maximum performance, all cores and clocks unlocked. |
| **nvpmodel** | NVIDIA command-line tool to set Jetson power modes. |
| **Pi-hole** | Network-level ad blocker that also acts as a DNS server; used here for DHCP reservations. |
| **Qdrant** | An open-source vector database optimized for similarity search in AI/RAG workloads. |
| **RAG** | Retrieval-Augmented Generation; a technique that feeds retrieved documents into an LLM prompt to ground responses in factual data. |
| **SoC** | System on a Chip; an integrated circuit combining CPU, GPU, memory controller, and I/O on one die. |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:29 PM EST.*
