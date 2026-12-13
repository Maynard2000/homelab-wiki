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

Both modules are G.Skill sticks (part `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native speed ceiling of the Skylake memory controller on this Z170 board without XMP profile support. Total installed RAM is **16 GB**. Two slots remain free for future expansion up to 32 GB if larger models or KV-cache headroom are needed.

## Configuration & Components

### Role Definitions

The node carries two active roles and one future role as declared in `profile_infra.yaml`:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Fast, low-latency inference |
| `bare-metal-inference` | Active | Direct hardware access, no VM |
| `code-scout` | Future | Planned code review/scouting |

Both defined and detected roles match — there is **no configuration drift** on this node.

### Services

The node runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `llama-server` | 8080 | (per inventory) | Enabled, running |

The detected model on port 8080 is `qwen2.5-coder-7b`, confirmed in the status block as `:8080 -> qwen2.5-coder-7b`. This is the node's sole inference workload.

### Status & Drift

| Field | Value |
|---|---|
| Defined status | Active |
| Detected status | Active |
| Drift | None |

The node is fully aligned between operator intent and machine-observed reality. No remediation is required.

## Deployment & Wiring

### Network Endpoint

The node is registered in the homelab inventory with the following endpoint details:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Defined per inventory variable
- **FQDN:** Defined per inventory variable

The node is reachable on the local network at its static IP. The `llama-server` API is exposed on port **8080**, following the same convention used across the homelab (e.g., `agx-orin` also serves its model on 8080).

### Service Management

The `llama-server` service is configured as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit name is referenced via inventory variables (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), keeping the service definition consistent with the homelab's infrastructure-as-code approach.

### Infrastructure-as-Code Integration

This node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Its hardware specs, roles, services, and status are all tracked. The inventory source is `~/homelab-iac/inventory.json`, and the IaC repo lives at `~/homelab-iac`. Hardware-specific details (DIMM slots, BIOS version, board vendor) are captured in the dedicated file `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`.

### Comparison with Tier-2 Node

| Attribute | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| GPU | GTX 1080 Ti (11 GB) | Orin nvgpu |
| Arch | x86_64 | aarch64 |
| Extra services | None | qdrant, raphael-rag |

The Tier-1 node is intentionally lean — a single model, single service, no vector database or RAG stack. This keeps it fast and focused for code completion tasks, while heavier reasoning and retrieval workloads are offloaded to `agx-orin`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm) designed for small builds. |
| **Skylake** | Intel's 6th-generation Core processor architecture (2015–2016). |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **GDDR5X** | A high-speed GPU memory standard; the GTX 1080 Ti uses 11 GB of it. |
| **DDR4** | Fourth-generation double data rate system memory (RAM). |
| **MT/s** | Mega Transfers per second — a measure of memory speed. |
| **XMP** | Extreme Memory Profile — an Intel BIOS feature for RAM overclocking. |
| **KV-cache** | Key-Value cache — stores attention keys/values during LLM inference to avoid recomputation. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files. |
| **Drift** | Mismatch between declared intent and actual machine state. |
| **FQDN** | Fully Qualified Domain Name — a hostname with its full domain suffix. |
| **Tier-1 Fast Tactician** | Homelab role: fast, low-latency inference for quick tasks. |
| **Tier-2

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:43 AM EST.*
