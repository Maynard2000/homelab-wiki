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
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM1 | Empty | — | — |

Total installed RAM is **16 GB** (2 × 8 GB G.Skill F4-3200C16-8GTZ sticks running at 2133 MT/s). Two slots remain free, leaving room for expansion up to 64 GB if future workloads demand it.

---

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role, all tracked in `profile_infra.yaml`:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Fast, low-latency inference |
| `bare-metal-inference` | Active | Runs directly on hardware |
| `code-scout` | Future | Planned code review/scouting |

Both defined and detected roles match — there is **no configuration drift** on this node. The `status.drift` field is `none`, meaning the operator's intent and the machine's observed reality are fully aligned.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| State | enabled / running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process listens on port **8080** and serves the `qwen2.5-coder-7b` model. This is confirmed in both the `defined` (operator intent) and `detected` (machine-observed) service lists, with the model identifier matching exactly. The systemd unit name is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` in the profile, resolving from the central inventory.

### Status & Drift Tracking

The node's status is tracked across three dimensions in `profile_infra.yaml`:

- **Defined**: `active` — operator expects it running
- **Detected**: `active` — discovery confirms it is running
- **Future**: `active` — planned state remains active

The loaded model mapping is explicit: `:8080 -> qwen2.5-coder-7b`. This means any request to port 8080 on this node routes to the Qwen 2.5 Coder 7B model.

---

## Deployment & Wiring

### Network Endpoint

The node is registered in the homelab inventory with the following endpoint details:

| Property | Value |
|---|---|
| IP Address | `192.168.1.103` |
| SSH Port | From inventory (`ssh_port`) |
| FQDN | From inventory (`fqdn`) |
| Registered | `true` |

The node is fully registered and discoverable. Its IP address places it on the main homelab subnet (`192.168.1.0/24`), making it reachable by other nodes and the orchestrator.

### Systemd Service Management

The `llama-server` service is managed as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit file name is resolved from the inventory variable `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The service is in `running` state as confirmed by discovery.

### Infrastructure-as-Code Integration

This node is fully integrated into the homelab's IaC stack:

- **Inventory source**: `~/homelab-iac/inventory.json`
- **IaC repo**: `~/homelab-iac`
- **Hardware spec file**: `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`
- **Profile definition**: `homelab-iac/profile_infra.yaml`

The hardware YAML captures low-level details (DMI data, DIMM slot population, BIOS version), while the profile YAML defines the node's logical role, services, and status. The `schema_version` is `1.0`, and the inventory snapshot date is `2026-12-03T13:50:21Z`.

### Comparison with Tier-2 Node

| Aspect | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Focus | Code generation | Deep reasoning |
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Extra services | — | qdrant, raphael-rag |

The Tier-1 node is purpose-built for speed and code tasks, while the Tier-2 node handles larger models and additional services like vector search (Qdrant) and RAG (raphael-rag).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small builds. |
| **DDR4** | Double Data Rate 4 — the current-generation RAM standard for desktops. |
| **MT/s** | Mega Transfers per second — measures memory data rate. |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large AI models. |
| **GDDR5X** | A high-speed GPU memory type

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:23 AM EST.*
