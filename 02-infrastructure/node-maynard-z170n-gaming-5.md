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

Total installed RAM is **16 GB** in dual-channel configuration. The DIMMs are G.Skill modules (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum supported by the Skylake memory controller on this Z170 board without XMP profile adjustments. Two slots remain free, leaving room for expansion up to 64 GB if needed.

## Configuration & Components

### Role Definitions

The node carries two active roles, both defined and detected with no drift:

- **`tier-1-fast-tactician`** — Prioritizes speed and responsiveness over depth. This node handles quick-turnaround inference tasks where latency matters more than model size.
- **`bare-metal-inference`** — Runs inference workloads directly on hardware without containerization overhead, maximizing GPU utilization and minimizing latency.

One future role is registered:

- **`code-scout`** — Planned but not yet active. Excluded from drift calculations per the `state_semantics` policy.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| Unit | `llama-server.service` |
| State | enabled / running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` service is the sole inference endpoint. It exposes an OpenAI-compatible API on port 8080, serving the `qwen2.5-coder-7b` model. The detected state confirms the model is actively loaded and the service is running — no drift between defined intent and observed reality.

### Drift Status

| Field | Value |
|---|---|
| Defined status | active |
| Detected status | active |
| Drift | none |

The node is fully aligned with its declared configuration. All defined roles match detected roles, and the service state is consistent.

## Deployment & Wiring

### Network & Endpoint

The node is registered in the homelab inventory with the following endpoint details:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Configured via inventory variable (`${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`)
- **FQDN:** Configured via inventory variable (`${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`)

### Service Port Map

| Service | Port | Protocol |
|---|---|---|
| `llama-server` | 8080 | HTTP (API) |
| SSH | Per inventory | TCP |

Port 8080 is the primary inference API endpoint. Any client or orchestrator needing code-focused completions should target `192.168.1.103:8080`.

### Systemd Unit

The `llama-server` service runs as a systemd unit (`llama-server.service`) with state `enabled`, meaning it starts automatically on boot. The unit is managed outside of Docker — consistent with the `bare-metal-inference` role designation.

### Infrastructure-as-Code Integration

The node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Its configuration references inventory variables for OS, init system, Docker status, and service details, keeping the profile declarative while sourcing runtime specifics from `~/homelab-iac/inventory.json`. The hardware YAML at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` provides the low-level hardware inventory (DIMM details, BIOS version, board vendor) that feeds into the profile.

### Comparison with Tier-2 Node

| Aspect | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Focus | Code generation | Deep reasoning |
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |

The two nodes complement each other: maynard handles fast, tactical code tasks while agx-orin handles larger-model strategic analysis.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **Mini-ITX** — A compact motherboard form factor (170mm × 170mm) designed for small-form-factor builds. Trades expansion slots for size.
- **XMP** — eXtreme Memory Profile. An Intel-defined BIOS feature that lets RAM run at its rated speed (e.g., 3200 MT/s) rather than the JEDEC default (2133 MT/s on this platform).
- **DDR4** — Fourth-generation Double Data Rate Synchronous Dynamic Random-Access Memory. The current standard for desktop RAM.
- **MT/s** — Mega Transfers per second. Measures how many data transfers memory performs per second. Often colloquially called "MHz" but technically distinct.
- **VRAM** — Video Random-Access Memory. Dedicated memory on a GPU, critical for loading large model weights.
- **GDDR5X** — An enhanced version of GDDR5 SDRAM used on high-performance GPUs. Provides higher bandwidth than standard GDDR5.
- **LLM** — Large Language Model. A neural network trained on vast text data to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:08 PM EST.*
