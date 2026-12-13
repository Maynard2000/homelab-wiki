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

Both modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for Skylake on this board without XMP profile support. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 64 GB.

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role, all tracked in `profile_infra.yaml`:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Fast, low-latency inference |
| `bare-metal-inference` | Active | Direct hardware access, no VM |
| `code-scout` | Future | Planned code review/scouting |

Both defined and detected roles match — **zero drift** — meaning the node's observed state aligns perfectly with operator intent.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| Unit | `llama-server.service` |
| State | enabled, running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process is detected as running on port 8080, serving the `qwen2.5-coder-7b` model. This is the node's sole inference endpoint. The status block confirms `:8080 -> qwen2.5-coder-7b` as the active model binding.

### Endpoint Configuration

The node's network identity is managed through the inventory system:

- **IP Address**: `192.168.1.103`
- **SSH Port**: Defined via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: Defined via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

All endpoint values are templated through the inventory variable system, allowing centralized management across the homelab.

## Deployment & Wiring

### Systemd Service

The `llama-server` runs as a systemd unit (`llama-server.service`) with state `enabled`, meaning it starts automatically on boot. The unit is defined in the node's service configuration and detected as actively running.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| `llama-server` | 8080 | HTTP |
| SSH | Inventory-defined | TCP |

Port 8080 is the primary inference API endpoint. Any client in the homelab can reach the model by sending requests to `192.168.1.103:8080`.

### IaC Integration

The node is fully registered in `profile_infra.yaml` with:

- **Schema version**: 1.0
- **Inventory source**: `~/homelab-iac/inventory.json`
- **IaC repo**: `~/homelab-iac`
- **Node YAML**: `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`

The hardware YAML captures full system details including vendor info (`Gigabyte Technology Co., Ltd.`), BIOS version, and per-slot memory data. The profile YAML captures roles, services, and status — all with defined/detected/future state tracking for drift analysis.

### Drift Status

| Category | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | 2 active | 2 active | none |
| Services | llama-server | llama-server | none |

The node is fully converged. No configuration drift exists between intended and observed state.

### Comparison with Tier-2 Node

For context, `agx-orin` runs a larger model (`Qwen4-35B-A3B`) on ARM architecture with additional services (Qdrant, Raphael-RAG). `maynard` is purpose-built for speed over depth — a 7B coder model on dedicated x86 hardware with a discrete GPU, optimized for fast code completion rather than broad strategic reasoning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds |
| **DDR4** | Fourth-generation Double Data Rate synchronous dynamic RAM — the current mainstream memory standard |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **XMP** | Extreme Memory Profile — an Intel BIOS feature for overclocking RAM to rated speeds |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large model weights |
| **GDDR5X** | A high-bandwidth GPU memory type used on the GTX 1080 Ti |
| **LLM** | Large Language Model — AI models trained on vast text data for generation tasks |
| **IaC** | Infrastructure as Code — managing servers through declarative config files |
| **Drift** | The difference between defined (intended) state and detected (actual) state |
| **FQDN** | Fully Qualified Domain Name — a complete domain address (e.g., `host.lan`) |
| **Skylake** | Intel's 6th-generation Core microarchitecture

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:49 PM EST.*
