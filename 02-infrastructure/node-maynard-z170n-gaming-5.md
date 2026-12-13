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

Both modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Skylake memory controller on this board without XMP. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 64 GB.

## Configuration & Components

### Role Definitions

The node carries two active roles, both defined and detected (no drift):

- **`tier-1-fast-tactician`** — Fast, low-latency inference for tactical/coding tasks.
- **`bare-metal-inference`** — Runs inference directly on hardware without containerization overhead.

One future role is registered:

- **`code-scout`** — Planned; not yet active or detected.

### Service Inventory

The node runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `llama-server` | 8080 | (per inventory) | enabled |

The detected state confirms `llama-server` is **running** on port `8080`, serving the model `qwen2.5-coder-7b`. The loaded model mapping is:

```
:8080 -> qwen2.5-coder-7b
```

No future services are planned for this node (`future: []`).

### Drift Status

The node's status is fully aligned:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |

No configuration drift has been detected. The defined intent and observed reality are in agreement.

## Deployment & Wiring

### Network Endpoint

The node is registered in the IaC inventory with the following endpoint configuration:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Per inventory variable (`${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`)
- **FQDN:** Per inventory variable (`${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`)

### Inference Service

The `llama-server` service listens on **port 8080**, the same port used by `llama-server` on `agx-orin`. This is consistent across the homelab — each node runs its own LLM server on a standardized port, allowing clients to target different nodes by address while using the same port convention.

The service is defined as `enabled` in the profile, meaning it starts automatically. The unit name is managed via inventory variables, keeping the systemd unit reference centralized.

### IaC Registration

The node is fully registered in `profile_infra.yaml` under the key `maynard-Z170N-Gaming-5`. Its hardware specs, roles, services, and status are all declared. The inventory snapshot date is **2026-12-03T13:50:21Z**, and the node's data is sourced from `~/homelab-iac/inventory.json`.

Key inventory variables referenced for this node:

- `ram_gb` — Total installed memory
- `os` — Operating system
- `init` — Init system (systemd)
- `docker` — Docker availability
- `services.llm.port` — LLM service port
- `services.llm.unit` — systemd unit name

### Comparison with Tier-2 Node

| Attribute | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model served | qwen2.5-coder-7b | Qwen4-35B-A3B |
| GPU | GTX 1080 Ti (11 GB) | Orin (nvgpu) |
| Arch | x86_64 | aarch64 |
| Extra services | None | qdrant, raphael-rag |

The Tier-1 node is leaner — a single-purpose inference endpoint — while the Tier-2 node also hosts vector database and RAG services alongside its LLM server.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds. |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM, the current mainstream desktop memory standard. |
| **MT/s** | Mega Transfers per second — measures memory data rate. |
| **XMP** | Extreme Memory Profile — Intel's overclocking profile for RAM beyond JEDEC defaults. |
| **LLM** | Large Language Model — a neural network trained on text for generation/completion tasks. |
| **IaC** | Infrastructure as Code — managing servers through declarative, version-controlled files. |
| **Drift** | The difference between defined (intended) configuration and detected (actual) state. |
| **FQDN** | Fully Qualified Domain Name — a complete domain name identifying a specific host. |
| **Skylake** | Intel's 6th-generation Core microarchitecture (2015–2016), used in the i7-6700K. |
| **GDDR5X** | An enhanced variant of GDDR5 S

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:48 AM EST.*
