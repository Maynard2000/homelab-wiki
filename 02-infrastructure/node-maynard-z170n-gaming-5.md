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

Total installed RAM is **16 GB** across two matched sticks (G.Skill `F4-3200C16-8GTZ`, rated for 3200 MT/s but running at the platform's 2133 MT/s ceiling). Two slots remain free, leaving room for expansion up to 64 GB if future workloads demand it.

---

## Configuration & Components

### Role Definitions

The node carries two active roles, both defined in `profile_infra.yaml` and confirmed by discovery:

| Role | Status | Purpose |
|---|---|---|
| `tier-1-fast-tactician` | Active | Low-latency code inference |
| `bare-metal-inference` | Active | Direct GPU access, no containers |
| `code-scout` | Future | Planned automated code review |

The `bare-metal-inference` designation means the node runs inference directly on the host OS without containerization overhead — important for squeezing maximum throughput from the GTX 1080 Ti's limited VRAM.

### Services

The node runs a single service:

| Service | Port | Unit | State |
|---|---|---|---|
| `llama-server` | 8080 | `llama-server.service` | enabled, running |

The detected model is `qwen2.5-coder-7b`, served on port 8080. This is the only service currently defined or detected — a lean, single-purpose configuration.

### Drift Status

Per `profile_infra.yaml`, the node's status shows:

- **Defined:** active
- **Detected:** active
- **Drift:** none

This means the machine's observed state matches the operator's declared intent perfectly. No configuration drift has been detected.

### Loaded Models

| Port | Model |
|---|---|
| 8080 | `qwen2.5-coder-7b` |

The node currently loads one model. The `qwen2.5-coder-7b` is a 7-billion parameter model fine-tuned for code tasks, fitting comfortably within the GTX 1080 Ti's 11 GB VRAM budget at appropriate quantization levels.

---

## Deployment & Wiring

### Network Endpoint

| Parameter | Value |
|---|---|
| IP Address | 192.168.1.103 |
| SSH Port | Referenced via inventory |
| FQDN | Referenced via inventory |

The node is registered (`registered: true`) in the homelab inventory and reachable at its LAN address.

### Systemd Service

The `llama-server` runs as a systemd unit (`llama-server.service`) configured to start on boot (`state: enabled`). This ensures the inference endpoint is available after any reboot without manual intervention.

### Infrastructure-as-Code Integration

The node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Its hardware specs, roles, services, and status are all managed declaratively. The inventory source lives at `~/homelab-iac/inventory.json`, with the IaC repo at `~/homelab-iac`.

Key variables referenced from inventory:

- `INVENTORY.maynard-Z170N-Gaming-5.ram_gb` — total RAM
- `INVENTORY.maynard-Z170N-Gaming-5.os` — operating system
- `INVENTORY.maynard-Z170N-Gaming-5.init` — init system
- `INVENTORY.maynard-Z170N-Gaming-5.docker` — Docker availability
- `INVENTORY.maynard-Z170N-Gaming-5.services.llm.port` — LLM service port
- `INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit` — systemd unit name

### Comparison with Tier-2 Node

| Aspect | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Focus | Code generation | Strategic reasoning |
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Jetson Orin (nvgpu) |
| Services | 1 (llama-server) | 3 (llama, qdrant, rag) |

The Tier-1/Tier-2 split allows the homelab to route fast, tactical code queries to `maynard` while reserving deeper analytical work for `agx-orin`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small-form-factor builds |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large model weights |
| **DDR4** | Double Data Rate 4 SDRAM — current-generation system memory standard |
| **MT/s** | Mega Transfers per second — memory speed metric (not MHz) |
| **LLM** | Large Language Model — AI model trained on text to generate/complete language |
| **IaC** | Infrastructure as Code — managing servers via declarative config files |
| **Drift** | Divergence between declared intent and observed reality |
| **Systemd** | Linux init system and service manager;

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:08 AM EST.*
