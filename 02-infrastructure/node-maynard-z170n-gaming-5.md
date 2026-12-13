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

Both modules are G.Skill sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for Skylake on this board without XMP profile support. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 64 GB.

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role:

| Role | Status | Purpose |
|---|---|---|
| `tier-1-fast-tactician` | Active | Low-latency code inference |
| `bare-metal-inference` | Active | Direct GPU access, no containers |
| `code-scout` | Future | Automated code review (planned) |

Both defined and detected roles match — there is **no configuration drift** on this node.

### Service: llama-server

The node runs a single service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| State | Enabled / Running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process serves the `qwen2.5-coder-7b` model on port 8080. This is the same port used by `llama-server` on `agx-orin`, but the models differ — maynard runs the 7B coder variant for fast code completion, while agx-orin runs the 35B strategic model for deeper reasoning.

### Status & Drift

The node's status is fully aligned across all dimensions:

- **Defined state:** active
- **Detected state:** active
- **Future state:** active
- **Drift:** none

The loaded model on port 8080 is confirmed as `qwen2.5-coder-7b`, matching the defined intent.

## Deployment & Wiring

### Network Endpoint

The node is registered in the homelab inventory with the following endpoint configuration:

| Property | Value |
|---|---|
| IP address | `192.168.1.103` |
| SSH port | Defined via inventory |
| FQDN | Defined via inventory |
| Inference port | `8080` |

The node is accessible on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, making it reachable by other homelab services or client applications for code generation requests.

### Infrastructure as Code

The node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Its hardware specs, roles, services, and status are all managed through the IaC repository at `~/homelab-iac`. The node's hardware details are further specified in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`.

Key inventory references used by the profile:

- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` — network address
- `${INVENTORY.maynard-Z170N-Gaming-5.ram_gb}` — total RAM
- `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` — inference port
- `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` — systemd unit name

### Comparison with Tier-2 Node

| Aspect | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Focus | Code generation | Strategic reasoning |
| GPU | GTX 1080 Ti (11 GB) | Orin nvgpu |
| Extra services | None | qdrant, raphael-rag |

Maynard is purpose-built for speed and code tasks. It runs lean — one service, one model — without the vector database or RAG services that agx-orin carries.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **Skylake** | Intel's 6th-generation Core processor architecture (2015–2016), succeeded by Kaby Lake. |
| **DDR4** | Double Data Rate 4 SDRAM — the current mainstream memory standard before DDR5. |
| **MT/s** | Mega Transfers per second — measures memory data rate. 2133 MT/s is the base Skylake speed. |
| **XMP** | Extreme Memory Profile — Intel's overclocking profile for RAM to run above base speeds. |
| **VRAM** | Video RAM — memory on the GPU, critical for loading large model weights. |
| **GDDR5X** | A high-bandwidth GPU memory type used on the GTX 1080 Ti. |
| **IaC** | Infrastructure as Code — managing server configs through declarative files (YAML, etc.) rather than manual setup. |
| **Drift** | A mismatch between defined intent and detected reality — signals misconfiguration. |
| **Tier-1 Fast Tact

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:22 AM EST.*
