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

Both installed modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Skylake memory controller on this board without XMP overclocking. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 32 GB (or 64 GB with all four slots populated).

## Configuration & Components

### Role Definitions

The node carries three role classifications in `profile_infra.yaml`:

| Category | Roles |
|---|---|
| **Defined** (intent) | `tier-1-fast-tactician`, `bare-metal-inference` |
| **Detected** (observed) | `tier-1-fast-tactician`, `bare-metal-inference` |
| **Future** (planned) | `code-scout` |

Defined and detected roles are in full alignment — no drift. The `code-scout` role is excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Service: llama-server

The node runs a single defined service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| Systemd unit | Defined via inventory variable |
| State | `enabled` (defined), `running` (detected) |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` service is the sole inference endpoint. It listens on port **8080** and serves the `qwen2.5-coder-7b` model. This is confirmed by both the defined service configuration and the detected runtime state, with no drift between intent and reality.

### Node Status

| Field | Value |
|---|---|
| Defined status | `active` |
| Detected status | `active` |
| Drift | `none` |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

The node is fully operational with zero configuration drift. All defined services are running as expected.

### Endpoint Configuration

The node's endpoint details (IP address, SSH port, FQDN) are managed through inventory variables in `profile_infra.yaml`:

- **Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH port**: Managed via inventory
- **FQDN**: Managed via inventory

## Deployment & Wiring

### Network Exposure

The node exposes a single service port:

| Port | Service | Protocol |
|---|---|---|
| 8080 | `llama-server` | HTTP |

This is the standard port for llama.cpp-based inference servers, providing an OpenAI-compatible API for chat completions, code generation, and other LLM tasks.

### Systemd Integration

The `llama-server` service is configured as a systemd unit with `enabled` state, ensuring it starts automatically on boot. The unit name is defined via the inventory variable `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the configuration DRY and centrally managed.

### Infrastructure-as-Code

The node is fully registered in the homelab IaC stack:

- **Hardware spec**: Defined in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`
- **Role & service profile**: Defined in `homelab-iac/profile_infra.yaml`
- **Inventory source**: `~/homelab-iac/inventory.json`
- **IaC repo**: `~/homelab-iac`

The inventory snapshot date is `2026-12-03T13:50:21Z`. All hardware specs, roles, and services flow from this central inventory through variable references, enabling consistent management across the homelab.

### Comparison with Tier-2 Node

| Aspect | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model | qwen2.5-coder-7b | Qwen4-35B |
| Focus | Code generation | Strategic reasoning |
| Arch | x86_64 | aarch64 |
| Services | llama-server | llama-server, qdrant, raphael-rag |

The Tier-1/Tier-2 split allows the homelab to route fast, code-focused requests to `maynard` while reserving `agx-orin` for deeper analysis with larger models and additional services like vector search (Qdrant) and RAG pipelines.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **MT/s** | Mega Transfers per second — measures memory data rate. DDR4-2133 transfers 2133 million times per second. |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **GDDR5X** | A high-speed GPU memory standard used on the GTX 1080 Ti. |
| **IaC** | Infrastructure as Code — managing servers through declarative config files

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:19 AM EST.*
