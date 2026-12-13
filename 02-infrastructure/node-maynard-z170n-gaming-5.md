# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is the homelab's **Tier-1 Fast Tactician** — a bare-metal inference node built for low-latency, code-focused LLM serving. It runs a compact Mini-ITX build centered on a Skylake-era desktop CPU paired with a dedicated GPU for accelerated inference.

The node's primary mission is to serve as a fast, responsive inference endpoint for coding tasks. It currently hosts the `qwen2.5-coder-7b` model, optimized for code generation and completion workloads. Its role classification — `tier-1-fast-tactician` — distinguishes it from the deeper, slower reasoning performed by Tier-2 nodes like `agx-orin`, which handles larger models for strategic analysis.

A future role, `code-scout`, is planned but not yet active. This would likely extend the node's capabilities into automated code review or scouting workflows.

### Hardware Platform

| Component | Detail |
|---|---|
| Motherboard | Gigabyte Z170N-Gaming 5 (Mini-ITX) |
| CPU | Intel Core i7-6700K @ 4.00 GHz |
| Architecture | x86_64 |
| GPU | NVIDIA GeForce GTX 1080 Ti |
| BIOS | F5 (2016-04-25) |

The Z170N-Gaming 5 is a Mini-ITX board, making this a space-efficient build. The i7-6700K is a 4-core/8-thread Skylake processor — not the most powerful CPU by modern standards, but more than adequate for inference workloads where the GPU does the heavy lifting. The GTX 1080 Ti, with 11 GB of GDDR5X VRAM, provides solid acceleration for 7B-parameter models.

### Memory Configuration

The board has 4 DIMM slots with a maximum capacity of 64 GB. Currently, two slots are populated:

| Slot | Size | Type | Speed |
|---|---|---|---|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM1 | Empty | — | — |

Both modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — likely the JEDEC default negotiated by the Z170 chipset without XMP profile activation. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 64 GB.

## Configuration & Components

### Role Definitions

The node carries two active roles, both defined and detected (no drift):

- **`tier-1-fast-tactician`** — Low-latency inference for rapid code generation and tactical queries.
- **`bare-metal-inference`** — Runs directly on hardware without containerization overhead, maximizing GPU throughput.

One future role is registered but not yet active:

- **`code-scout`** — Planned automated code review/scouting capability.

### Service Inventory

The node runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | (per inventory) | enabled, running |

The detected model on port 8080 is `qwen2.5-coder-7b`. This is a 7-billion-parameter Qwen model fine-tuned for code tasks, a good fit for the GTX 1080 Ti's 11 GB VRAM budget.

### Drift Status

The node reports **zero drift** — defined state matches detected state across all roles, services, and status fields. The node is `active` in both defined and detected status.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103` on the homelab LAN. SSH port and FQDN are managed via the inventory variable system (`${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`, `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`).

### Inference Service

The `llama-server` service listens on **port 8080**, serving the `qwen2.5-coder-7b` model. This follows the same port convention used across the homelab — `agx-orin` also runs `llama-server` on 8080 — enabling consistent client configuration regardless of which node handles a request.

The service unit name and port are templated in `profile_infra.yaml` via inventory variables, meaning the actual systemd unit file and port binding are managed through the central inventory rather than hardcoded.

### Infrastructure-as-Code Integration

The node is fully registered in `profile_infra.yaml` with:

- **Hardware specs** declared (CPU, GPU, architecture, memory).
- **Roles** defined and detected, with future roles tracked separately.
- **Services** defined with expected state, and detected state confirmed matching.
- **Status** tracked with drift calculation (currently `none`).

The node's hardware details are also captured in a dedicated file at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which stores low-level system information including vendor strings, BIOS version, and per-slot memory details.

### Comparison with Tier-2 Node

| Attribute | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| CPU | i7-6700K (x86_64) | Jetson AGX Orin (aarch64) |
| GPU | GTX 1080 Ti (11 GB) | Orin nvgpu |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B (GGUF) |
| Services | llama-server only | llama-server, qdrant, raphael-rag |

The Tier-1 node trades model size for speed — a 7B coder model on a discrete GPU versus a 35B MoE model on an embedded SoC. This split lets the homelab route code-completion requests to the fast node while reserving the Orin for heavier strategic reasoning and RAG-backed queries.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **Skylake** | Intel's 6th-generation Core microarchitecture (2015–2016), the generation of the i7-6700K. |
| **VRAM** | Video RAM — memory on a GPU, used to hold model weights during inference. |
| **GDDR5X** | A high-bandwidth GPU memory standard used on the GTX 1080 Ti. |
| **DDR4** | Fourth-generation double data rate synchronous dynamic RAM, the system memory type here. |
| **MT/s** | Mega Transfers per second — a measure of memory bandwidth/speed. |
| **XMP** | Extreme Memory Profile — an Intel BIOS feature that enables rated (over-clocked) RAM speeds. |
| **JEDEC** | The standards body that defines default memory timings; 2133 MT/s is the DDR4 JEDEC default. |
| **LLM** | Large Language Model — AI models trained on vast text to generate and reason about language and code. |
| **GGUF** | A model file format optimized for CPU/GPU inference with llama.cpp-based runtimes. |
| **MoE

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:08 PM EST.*
