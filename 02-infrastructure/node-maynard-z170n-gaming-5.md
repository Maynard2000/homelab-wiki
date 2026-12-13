# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is the homelab's **Tier-1 Fast Tactician** — a bare-metal inference node built for low-latency, code-focused LLM serving. It runs a compact Mini-ITX build centered on a Skylake-era desktop CPU paired with a dedicated GPU for accelerated inference.

The node's primary mission is to serve as a fast, responsive inference endpoint for coding tasks. It currently hosts the `qwen2.5-coder-7b` model, optimized for code generation and completion workloads. Its role classification — `tier-1-fast-tactician` — distinguishes it from the deeper, slower reasoning performed by Tier-2 nodes like `agx-orin`, which handles larger models (Qwen4-35B) for strategic analysis.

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
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Both installed modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Z170 chipset without XMP profile support on this board. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 64 GB.

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Fast, low-latency inference |
| `bare-metal-inference` | Active | Direct hardware access, no VM |
| `code-scout` | Future | Planned code review/scouting |

Both defined and detected roles match — there is **no configuration drift** on this node. The status is `active` across defined, detected, and future states.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| Systemd unit | Defined in inventory |
| State | Enabled & running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` service is the sole inference endpoint. It listens on port **8080** and serves the `qwen2.5-coder-7b` model — a 7-billion-parameter model fine-tuned for code generation. This is confirmed by the `loaded_models` status entry: `:8080 -> qwen2.5-coder-7b`.

Unlike `agx-orin`, which runs multiple services (Qdrant, Raphael-RAG, and llama-server), `maynard` is intentionally lean — a single-purpose inference node with minimal overhead.

### Comparison with Tier-2 Node

| Property | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| CPU | i7-6700K (x86_64) | Jetson AGX Orin (aarch64) |
| GPU | GTX 1080 Ti (11 GB) | Orin nvgpu |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Services | 1 (llama-server) | 3 (llama, qdrant, rag) |

The tier split is deliberate: maynard handles fast, frequent code queries while agx-orin takes on heavier strategic reasoning with larger models.

## Deployment & Wiring

### Network & Endpoint

The node is registered in `profile_infra.yaml` with its endpoint details resolved from the inventory:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Defined in inventory (`ssh_port`)
- **FQDN:** Defined in inventory (`fqdn`)

The node is accessible on the local network at `192.168.1.103`. The `llama-server` API is reachable at `192.168.1.103:8080`.

### Systemd & Init

The `llama-server` service is managed as a systemd unit (the `unit` field is defined in inventory). The service state is `enabled`, meaning it starts automatically on boot. The node's init system is defined in the inventory under `init` — consistent with a standard Linux installation running systemd.

### Infrastructure as Code

The node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. All configuration follows the homelab's state semantics:

- **Defined:** Operator-authored intent (authoritative)
- **Detected:** Machine-observed reality (read-only, refreshed by discovery)
- **Future:** Planned work (excluded from drift calculations)

Currently, defined and detected states are in perfect alignment — no drift. The `future` array for services is empty, meaning no additional services are planned beyond the `code-scout` role.

### Drift Status

| State | Value |
|---|---|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

The node is healthy and matches its declared configuration exactly.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **DDR4** | Double Data Rate 4 SDRAM — the current-generation (pre-DDR5) system memory standard. |
| **MT/s** | Mega Transfers per second — measures memory data rate. |
| **XMP** | Extreme Memory Profile — an Intel BIOS feature for running RAM at rated speeds above the chipset default. |
| **LLM** | Large Language Model — a neural network trained on text, capable of generation and reasoning. |
| **7B** | 7 Billion parameters — a model size class balancing capability and hardware requirements. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:57 AM EST.*
