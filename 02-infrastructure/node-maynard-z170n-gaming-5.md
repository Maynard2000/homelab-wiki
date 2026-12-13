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

Total installed RAM is **16 GB** (2 × 8 GB G.Skill F4-3200C16-8GTZ sticks running at 2133 MT/s). Two slots remain free for future expansion up to 64 GB. The DIMMs are rated for 3200 MT/s but are clocked down to 2133 MT/s, likely due to the Z170 chipset's native DDR4 support without XMP enabled in BIOS.

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role, all tracked in `profile_infra.yaml`:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Fast, low-latency inference |
| `bare-metal-inference` | Active | Runs directly on hardware |
| `code-scout` | Future | Planned code review/scouting |

Both defined and detected roles match — there is **no configuration drift** on this node. The status block confirms `drift: none` across defined, detected, and future states.

### Services

The node runs a single service:

| Service | Port | Unit | State |
|---|---|---|---|
| `llama-server` | 8080 | (per inventory) | Running |

The `llama-server` service is defined as `enabled` in the IaC profile and detected as `running` on port 8080. It currently serves the `qwen2.5-coder-7b` model, as confirmed by the loaded models registry:

```
:8080 -> qwen2.5-coder-7b
```

This is the node's sole inference endpoint. Unlike `agx-orin`, which runs multiple services (qdrant, raphael-rag, llama-server), `maynard` is purpose-built for a single workload — keeping the stack lean and latency minimal.

### Endpoint Configuration

The node's network identity is managed through the inventory system:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Defined via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Defined via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

The node is registered (`registered: true`) in the homelab inventory and participates in automated discovery.

## Deployment & Wiring

### Systemd Service

The `llama-server` runs as a systemd unit (referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` in the profile). The service is set to `enabled`, meaning it starts automatically on boot. The unit name follows the homelab convention of `<service-name>.service`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| 8080 | llama-server | HTTP |
| 22 (default) | SSH | TCP |

Port 8080 is the LLM inference API endpoint. Any client on the homelab network can reach the model at `http://192.168.1.103:8080`. This mirrors the same port used on `agx-orin`, providing a consistent API surface across inference nodes — clients can swap between Tier-1 and Tier-2 backends without changing port configuration.

### IaC Integration

The node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Hardware specs, roles, services, and status are all tracked. The `inventory_source` points to `~/homelab-iac/inventory.json`, and the `iac_repo` is `~/homelab-iac`. Variable interpolation (e.g., `${INVENTORY.maynard-Z170N-Gaming-5.ram_gb}`) means actual values are resolved at runtime from the inventory, keeping the profile portable across environments.

### Drift Monitoring

The profile tracks three state dimensions:

- **Defined:** Operator-authored intent (authoritative)
- **Detected:** Machine-observed reality (read-only, refreshed by discovery)
- **Future:** Planned work (excluded from drift calculations)

Currently, all three dimensions are aligned with `drift: none`. The `future` array for services is empty (`[]`), meaning no new services are planned beyond the `code-scout` role.

### Comparison with agx-orin

| Aspect | maynard | agx-orin |
|---|---|---|
| Tier | Tier-1 (fast) | Tier-2 (deep) |
| Model | qwen2.5-coder-7b | Qwen4-35B |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Arch | x86_64 | aarch64 |
| Services | 1 (llama-server) | 3 (qdrant, rag, llama) |

The architectural split is intentional: `maynard` handles quick code tasks with a small, fast model, while `agx-orin` handles heavier strategic reasoning with a larger model and additional services like vector search (qdrant) and RAG (raphael-rag).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm),

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:03 AM EST.*
