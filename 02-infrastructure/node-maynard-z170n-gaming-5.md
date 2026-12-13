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

Both modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Skylake memory controller on this board without XMP. Total installed RAM is **16 GB**, with two empty slots available for expansion up to 32 GB (or 64 GB with full population).

---

## Configuration & Components

### Role Definitions

The node carries two active roles per `profile_infra.yaml`:

- **`tier-1-fast-tactician`** — Fast, low-latency inference for tactical/coding tasks.
- **`bare-metal-inference`** — Runs directly on hardware without containerization overhead.

A **future** role of `code-scout` is declared but excluded from drift calculations until activated.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| State | enabled / running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process is detected as **running** on port 8080, serving the `qwen2.5-coder-7b` model. This matches the defined intent — there is **no drift** between declared and observed state.

### Drift Status

Per `profile_infra.yaml`, the node's status is:

- **Defined:** active
- **Detected:** active
- **Future:** active
- **Drift:** none

The node is fully aligned with its declared configuration. No unplanned services, no missing units, no port conflicts.

---

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|---|---|
| IP Address | `192.168.1.103` |
| SSH Port | Defined via `${INVENTORY}` |
| FQDN | Defined via `${INVENTORY}` |

The node is reachable on the local `192.168.1.0/24` network. SSH access is managed through the inventory variable system, keeping credentials and port assignments centralized in `inventory.json`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | `llama-server` | HTTP |

Port 8080 is the sole exposed service port. This is the OpenAI-compatible API endpoint used by downstream tools and the RAG pipeline to send inference requests.

### Systemd & Init

The node's init system is defined via `${INVENTORY.maynard-Z170N-Gaming-5.init}`. The `llama-server` service is managed as a systemd unit (state: `enabled`), ensuring it starts on boot and restarts on failure. The unit name is resolved from `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`.

### Infrastructure-as-Code Integration

The node is registered in `profile_infra.yaml` with `registered: true`. Its hardware specs, roles, and services are all parameterized through `${INVENTORY}` variable references, meaning:

1. **`inventory.json`** holds the raw values (IP, RAM, OS, ports, unit names).
2. **`profile_infra.yaml`** references those values via variable interpolation.
3. **`hardware/maynard-z170n-gaming-5.yaml`** stores the low-level hardware discovery data (DMI/SMBIOS details, DIMM slot mapping, BIOS version).

This three-layer structure means hardware changes only require updating the hardware YAML, while service/role changes go through the profile. The inventory JSON bridges the two.

### Comparison with Tier-2 Node

| Property | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Services | 1 (llama-server) | 3 (llama, qdrant, rag) |

The Tier-1 node is intentionally lean — one model, one service, minimal overhead. The Tier-2 node (`agx-orin`) runs a larger model and additional services like Qdrant (vector DB) and the RAG server.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **DDR4** | Double Data Rate 4 — the current-generation SDRAM standard, offering higher bandwidth than DDR3. |
| **MT/s** | Mega Transfers per second — measures memory data rate. 2133 MT/s is the base speed for early DDR4. |
| **XMP** | eXtreme Memory Profile — an Intel BIOS feature that overclocks RAM to its rated speed (e.g., 3200 MT/s). |
| **VRAM** | Video RAM — memory on the GPU, used to hold model weights during inference. |
| **GDDR5X** | A high-speed GPU memory type used on the GTX 1080 Ti, offering ~11 GB/s per pin.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:49 PM EST.*
