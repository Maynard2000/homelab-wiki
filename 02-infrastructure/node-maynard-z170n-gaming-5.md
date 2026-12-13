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

Both installed modules are G.Skill sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for Skylake on this board without XMP profile support. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 64 GB.

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role, all tracked in `profile_infra.yaml`:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Fast, low-latency inference |
| `bare-metal-inference` | Active | No containerization layer |
| `code-scout` | Future | Planned code review/scouting |

Both defined and detected roles are in agreement — **drift is `none`**. The node's status is `active` across defined, detected, and future states.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| Systemd unit | Referenced via `${INVENTORY...services.llm.unit}` |
| State | Enabled & running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process is confirmed running on port 8080, serving the `qwen2.5-coder-7b` model. This is the node's sole inference endpoint. The model is loaded and mapped as `:8080 -> qwen2.5-coder-7b` in the status block.

### Comparison with Tier-2 Node

For context, `agx-orin` runs a significantly larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) and hosts additional services including `qdrant` (port 6333) and `raphael-rag` (port 8002). The maynard node is intentionally lean — one model, one service, one job done fast.

## Deployment & Wiring

### Network Endpoint

The node is registered in the IaC inventory with the following endpoint configuration:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Referenced via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Referenced via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Systemd Service Management

The `llama-server` service is managed as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit name is templated in the inventory but resolves to the actual systemd unit file on the host. The service is confirmed in `running` state by discovery.

### Infrastructure-as-Code Integration

The node is fully registered in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Its hardware specs, roles, services, and status are all tracked with the standard three-state model:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Currently, defined and detected states are fully aligned with zero drift. The only future item is the `code-scout` role, which has no associated services yet (`future: []`).

### Hardware Inventory File

Detailed hardware specs are maintained in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which captures the full DIMM slot inventory, BIOS version, and board identification data. This file serves as the source of truth for physical hardware state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm), ideal for small builds |
| **DDR4** | Fourth-generation double data rate synchronous dynamic RAM |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference |
| **GDDR5X** | A high-speed GPU memory standard used on the GTX 1080 Ti |
| **LLM** | Large Language Model — AI models that generate and process text |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **FQDN** | Fully Qualified Domain Name — a complete domain address (e.g., `host.lan`) |
| **Drift** | Mismatch between defined (intended) state and detected (actual) state |
| **Systemd unit** | A service managed by the Linux systemd init system |
| **Skylake** | Intel's 6th-generation Core CPU microarchitecture (2015–2016) |
| **XMP** | Extreme Memory Profile — an Intel BIOS feature for RAM overclocking |
| **Tier-1** | First-tier role: fast, lightweight inference for quick tasks |
| **Tier-2** | Second-tier role: deeper, slower reasoning with larger models |
| **Bare-metal** | Running directly on hardware without a hypervisor or container layer |
| **7B**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 06:42 AM EST.*
