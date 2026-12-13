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

Both modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for Skylake without XMP profile support on this Z170 board. Total installed RAM is **16 GB**. Two slots remain free for future expansion.

## Configuration & Components

### Role Definitions

The node carries two active roles, both defined and detected (no drift):

- **`tier-1-fast-tactician`** — Low-latency inference for rapid code generation and tactical queries.
- **`bare-metal-inference`** — Runs directly on hardware without containerization overhead, maximizing GPU throughput.

One future role is registered:

- **`code-scout`** — Planned but not yet active; excluded from drift calculations.

### Service Inventory

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | (per inventory) | enabled / running |

The `llama-server` service is the node's sole declared service. It is currently running and serving the `qwen2.5-coder-7b` model on port **8080**. The loaded model is confirmed in the status block:

```
:8080 -> qwen2.5-coder-7b
```

### Drift Status

The node reports **zero drift** across all dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | tier-1-fast-tactician, bare-metal-inference | (matches) | none |
| Services | llama-server | llama-server | none |

This clean drift state means the node's observed reality matches the operator-authored intent exactly. No unplanned services are running, and no declared services are missing.

### Comparison with Tier-2 Node

| Attribute | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Services | llama-server only | llama, qdrant, raphael-rag |

The Tier-1 node is intentionally lean — a single-purpose inference endpoint. The Tier-2 node (`agx-orin`) runs additional services including a vector database (Qdrant on port 6333) and the RAG pipeline (port 8002), reflecting its role in deeper strategic analysis.

## Deployment & Wiring

### Network Endpoint

The node is registered in the homelab inventory with the following endpoint details:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Configured via inventory variable
- **FQDN:** Configured via inventory variable

### Service Wiring

The `llama-server` listens on port **8080**, the same port used by `agx-orin`'s llama-server. This is not a conflict — they are separate hosts on the same LAN. Clients route to the appropriate node based on workload type:

- **Code generation/completion** → `maynard` (`192.168.1.103:8080`)
- **Strategic reasoning** → `agx-orin` (port 8080)

### Infrastructure-as-Code

The node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration variables are templated from the inventory:

- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` — resolves to `192.168.1.103`
- `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` — resolves to `8080`
- `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` — systemd unit name
- `${INVENTORY.maynard-Z170N-Gaming-5.ram_gb}` — resolves to 16

The hardware YAML file (`homelab-iac/hardware/maynard-z170n-gaming-5.yaml`) stores detailed system information including vendor strings, BIOS version, and per-slot memory details — useful for hardware audits and capacity planning.

### Operational Notes

- The node runs **bare-metal** (no Docker containerization for inference), which eliminates container overhead and gives the GTX 1080 Ti direct access to model weights.
- The BIOS date (2016-04-25) is original to the Z170 platform. No BIOS updates have been applied, which is typical for a stable homelab node.
- With 16 GB system RAM and 11 GB VRAM, the node has headroom for the 7B model but would be constrained for larger models. The `code-scout` future role may require additional RAM or a GPU upgrade.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm), ideal for small builds |
| **VRAM** | Video RAM — memory on the GPU

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:46 AM EST.*
