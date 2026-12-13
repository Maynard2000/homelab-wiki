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

Total installed RAM is **16 GB** in dual-channel configuration (one DIMM per channel). The modules are G.Skill DDR4 sticks (part number `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — likely due to the Z170 chipset's native memory support without XMP enabled. Two slots remain free for future expansion up to 32 GB if needed.

## Configuration & Components

### Roles

The node's roles are tracked across three states in `profile_infra.yaml`:

- **Defined (intent):** `tier-1-fast-tactician`, `bare-metal-inference`
- **Detected (reality):** `tier-1-fast-tactician`, `bare-metal-inference`
- **Future (planned):** `code-scout`

Defined and detected roles are in full alignment — no drift. The `bare-metal-inference` designation confirms this node runs inference workloads directly on hardware rather than through containerization or orchestration layers.

### Services

The node runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| llama-server | 8080 | (from inventory) | enabled |

The `llama-server` service is detected as **running** on port `8080`, serving the `qwen2.5-coder-7b` model. This is a llama.cpp-based inference server exposing an OpenAI-compatible API, making it straightforward to integrate with downstream tools and the broader homelab AI stack.

The loaded model registry confirms:

```
:8080 -> qwen2.5-coder-7b
```

### Status & Drift

The node's status is **active** across all states (defined, detected, future) with **zero drift**. This means the operator's intent in `profile_infra.yaml` matches the machine's observed reality perfectly. No unplanned services are running, and no defined services are missing.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` on the homelab LAN. SSH access and FQDN are managed through the inventory system (`${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` and `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`). The node is registered (`registered: true`) in the infrastructure profile.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server | HTTP |

Port 8080 is the sole service port. Any API calls for code inference route here. The inventory variable `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` resolves to `8080` based on the detected state.

### Systemd & Init

The node uses systemd as its init system (referenced via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The `llama-server` service is managed as a systemd unit (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with `state: enabled`, meaning it starts automatically on boot.

### Infrastructure Management

The node is managed through the `homelab-iac` repository. Its hardware details are captured in `hardware/maynard-z170n-gaming-5.yaml`, and its service/role definitions live in `profile_infra.yaml`. The inventory snapshot date is `2026-12-03T13:50:21Z`. Docker support is tracked (`${INVENTORY.maynard-Z170N-Gaming-5.docker}`), though the current `bare-metal-inference` role suggests the primary workload runs natively rather than in containers.

### Position in the Cluster

Within the homelab's AI architecture, `maynard` serves as the fast-response tier. For comparison:

| Node | Role | Model |
|---|---|---|
| `maynard` (`192.168.1.103`) | Tier-1 Fast Tactician | qwen2.5-coder-7b |
| `agx-orin` | Tier-2 Deep Strategist | Qwen4-35B-A3B |

The Tier-1/Tier-2 split allows the system to route quick coding tasks to `maynard` for speed, while reserving `agx-orin` for deeper reasoning with larger models.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small builds. |
| **DDR4** | Double Data Rate 4 SDRAM — the current-generation (pre-DDR5) memory standard. |
| **MT/s** | Mega Transfers per second — measures memory data rate. |
| **VRAM** | Video RAM — memory on a GPU, critical for loading large models. |
| **GDDR5X** | A high-speed GPU memory type used on the GTX 1080 Ti. |
| **LLM** | Large Language Model — AI models trained on text to generate/complete language. |
| **B (in model names)** | Billions — e.g., 7B = 7 billion parameters. |
| **Drift** | Mismatch between defined intent and detected reality in IaC. |
| **IaC

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:26 PM EST.*
