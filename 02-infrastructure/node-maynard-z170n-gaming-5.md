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

Both installed modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Skylake memory controller on this board without XMP overclocking. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 64 GB.

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Fast, low-latency inference |
| `bare-metal-inference` | Active | Direct hardware access, no VM |
| `code-scout` | Future | Automated code review (planned) |

Both defined and detected roles match — there is **no configuration drift** on this node.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| State | enabled / running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process is the sole inference endpoint. It exposes an OpenAI-compatible API on port 8080, serving the `qwen2.5-coder-7b` model — a 7-billion-parameter model fine-tuned for code generation. The detected state confirms the model is loaded and actively serving on `:8080`.

Unlike `agx-orin`, which runs multiple services (Qdrant vector DB on 6333, Raphael-RAG on 8002, and llama-server on 8080), `maynard` is intentionally lean — a single-purpose inference box.

### Status & Drift

The node's status is `active` across all dimensions (defined, detected, and future). Drift is reported as **none**, meaning the operator's intent in `profile_infra.yaml` matches the machine's observed reality exactly. The loaded model mapping is:

```
:8080 -> qwen2.5-coder-7b
```

## Deployment & Wiring

### Network & Endpoint

| Property | Value |
|---|---|
| IP address | `192.168.1.103` |
| SSH port | Defined in inventory |
| FQDN | Defined in inventory |
| Inference port | `8080` |

The node is registered in the homelab inventory (`~/homelab-iac/inventory.json`) and referenced via variable interpolation in `profile_infra.yaml`. Endpoint details (SSH port, FQDN) are pulled from the inventory rather than hardcoded.

### Infrastructure as Code

The node is managed through the `homelab-iac` repository:

- **Hardware spec file**: `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` — captures low-level hardware discovery data (DMI info, memory slot details, BIOS version).
- **Infrastructure profile**: `~/homelab-iac/profile_infra.yaml` — defines roles, services, and expected state under the `maynard-Z170N-Gaming-5` key.

The profile uses a `schema_version: 1.0` format with a clear separation between **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work). Drift calculations compare defined vs. detected states.

### Service Management

The `llama-server` service is configured as a systemd unit (referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with state `enabled`, meaning it starts on boot. The service runs directly on bare metal — no Docker containerization is indicated for inference workloads on this node.

### Comparison with Tier-2 Node

| Aspect | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Services | 1 (llama-server) | 3 (llama, qdrant, rag) |
| Role | Fast inference | Deep reasoning |

The tiered architecture means `maynard` handles quick code completions and tactical queries, while heavier strategic analysis is offloaded to `agx-orin`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **Skylake** | Intel's 6th-generation Core processor architecture (2015–2016), the microarchitecture behind the i7-6700K. |
| **DDR4** | Double Data Rate 4 SDRAM — the current mainstream memory standard for desktops. |
| **MT/s** | Mega Transfers per second — measures memory data rate. 2133 MT/s is the base speed for DDR4-2133. |
| **XMP** | Extreme Memory Profile — Intel's overclocking profile for RAM to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:02 AM EST.*
