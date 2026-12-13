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

Both installed modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Skylake memory controller on this board without XMP profile support. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 32 GB (or 64 GB with full population).

## Configuration & Components

### Role Definitions

The node carries two active roles, both defined and detected with no drift:

- **`tier-1-fast-tactician`** — Low-latency inference for rapid code generation and tactical queries.
- **`bare-metal-inference`** — Runs directly on hardware without containerization overhead, maximizing GPU utilization.

One future role is declared:

- **`code-scout`** — Planned but not yet active. Excluded from drift calculations per the `state_semantics` policy.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| State | enabled / running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process is detected as running on port 8080, serving the `qwen2.5-coder-7b` model. This matches the defined intent exactly — **drift is `none`**, meaning the node's observed state aligns with its declared configuration.

### Status Summary

| Field | Value |
|---|---|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

The node is fully operational with no configuration drift. The `profile_infra.yaml` inventory snapshot (dated 2026-12-03) confirms all states are consistent.

## Deployment & Wiring

### Network & Endpoint

The node is registered in the homelab inventory with the following endpoint configuration:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Defined via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` (resolved from `inventory.json`)
- **FQDN:** Defined via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Port Map

| Service | Port | Protocol |
|---|---|---|
| `llama-server` | 8080 | HTTP |
| SSH | (inventory-defined) | TCP |

The `llama-server` exposes an OpenAI-compatible API on port 8080. Clients on the local network can reach it at `192.168.1.103:8080`.

### Infrastructure-as-Code Integration

The node is managed through the `homelab-iac` repository:

- **Hardware profile:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` — captures full hardware inventory including memory slot details, BIOS version, and board information.
- **Infrastructure profile:** `homelab-iac/profile_infra.yaml` — defines roles, services, and status tracking with the three-state model (`defined` / `detected` / `future`).
- **Inventory source:** `~/homelab-iac/inventory.json` — resolves variable references for IP, SSH port, RAM, OS, init system, and Docker availability.

The `state_semantics` in `profile_infra.yaml` govern how the node's configuration is tracked:

- **`defined`** — Operator-authored intent; authoritative.
- **`detected`** — Machine-observed reality; read-only, refreshed by discovery.
- **`future`** — Planned work; excluded from drift calculations.

### Comparison with Tier-2 Node

| Node | Model | Port |
|---|---|---|
| `maynard` (`192.168.1.103`) | `qwen2.5-coder-7b` | 8080 |
| `agx-orin` | `Qwen4-35B-A3B` | 8080 |

Both nodes serve `llama-server` on port 8080 but with different models. The maynard node focuses on fast code completion (7B parameters), while `agx-orin` handles larger strategic reasoning (35B parameters).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **VRAM** | Video Random-Access Memory — dedicated memory on a GPU, critical for loading large model weights. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM, the current standard for desktop memory. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; 2133 MT/s is DDR4-2133. |
| **XMP** | Extreme Memory Profile — an Intel BIOS feature that allows RAM to run above its JEDEC-rated speed. |
| **LLM** | Large Language Model — a neural network trained on text data for generation and reasoning tasks. |
| **

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 09:29 PM EST.*
