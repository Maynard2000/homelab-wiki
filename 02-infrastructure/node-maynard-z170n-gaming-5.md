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

Both modules are G.Skill sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Skylake memory controller on this board without XMP overclocking. Total installed RAM is **16 GB**, with two empty slots available for expansion up to 32 GB if needed.

## Configuration & Components

### Role Definitions

The node carries two active roles, both defined and detected (no drift):

- **`tier-1-fast-tactician`** — Low-latency inference for rapid code generation and tactical queries.
- **`bare-metal-inference`** — Runs directly on hardware without containerization overhead, maximizing GPU throughput.

One future role is registered:

- **`code-scout`** — Planned but not yet active; excluded from drift calculations.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service | `llama-server` |
| Port | `8080` |
| State | enabled / running |
| Model | `qwen2.5-coder-7b` |

The `llama-server` process is detected as running on port 8080, serving the `qwen2.5-coder-7b` model. This is confirmed in the node's status block: `:8080 -> qwen2.5-coder-7b`. The service is defined as `enabled`, meaning it starts automatically on boot.

### Drift Status

The node reports **zero drift** across all dimensions:

- **Defined state:** active
- **Detected state:** active
- **Future state:** active
- **Drift:** none

This means the operator's intent (defined) matches the machine-observed reality (detected) perfectly. No configuration gaps or unauthorized changes exist.

## Deployment & Wiring

### Network & Endpoint

The node is registered in the homelab inventory with the following endpoint configuration:

| Property | Value |
|---|---|
| IP Address | `192.168.1.103` |
| SSH Port | Defined via inventory |
| FQDN | Defined via inventory |

The endpoint details (SSH port, FQDN) are templated through `${INVENTORY.maynard-Z170N-Gaming-5.*}` variables, resolved from `~/homelab-iac/inventory.json`.

### Infrastructure as Code

The node is managed through the `homelab-iac` repository. Its hardware profile lives at:

```
homelab-iac/hardware/maynard-z170n-gaming-5.yaml
```

This file contains the full hardware inventory — system vendor, board details, BIOS version, memory slot mapping — captured via automated discovery. The node's role definitions, service declarations, and status tracking are maintained in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key.

### Service Management

The `llama-server` service is configured as a systemd unit (referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with state `enabled`. This ensures the inference endpoint is available immediately after boot without manual intervention.

### Comparison with Tier-2 Node

For context, the Tier-2 node `agx-orin` runs a significantly larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) on an ARM-based Jetson platform. The Tier-1/Tier-2 split means:

- **Tier-1 (`maynard`):** Fast responses, smaller model, code-focused.
- **Tier-2 (`agx-orin`):** Deeper reasoning, larger model, multi-service (also runs `qdrant` and `raphael-rag`).

The `maynard` node keeps things simple — one service, one model, one job done fast.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm), ideal for small builds. |
| **VRAM** | Video RAM — memory on a GPU, used to load model weights for inference. |
| **DDR4** | Double Data Rate 4 — the current-generation RAM standard for this platform. |
| **MT/s** | Mega Transfers per second — measures memory speed (roughly equivalent to MHz for DDR). |
| **XMP** | Extreme Memory Profile — an Intel BIOS feature to overclock RAM to rated speeds. |
| **LLM** | Large Language Model — an AI model trained on text, capable of generation and reasoning. |
| **IaC** | Infrastructure as Code — managing servers via version-controlled config files. |
| **Drift** | The gap between defined (intended) state and detected (actual) state on a node. |
| **FQDN** | Fully Qualified Domain Name — a complete domain address like `host.lan.example.com`. |
| **Skylake** | Intel's 6th-generation Core microarchitecture (2015–2016 era). |
| **GDDR5X** | A high-speed GPU memory type used on the GTX 1080 Ti. |
| **7B** | 7 billion parameters — a model size class balancing quality and speed. |
| **Tier-1** | The fastest, lowest-latency inference tier in the homelab role hierarchy. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:29 PM EST.*
