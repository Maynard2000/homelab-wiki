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

Both modules are G.Skill DDR4 sticks (part `F4-3200C16-8GTZ`), rated for 3200 MT/s but running at 2133 MT/s — the native maximum for the Skylake memory controller on this board without XMP tuning. This leaves 32 GB of headroom across the two empty slots if more RAM is needed.

## Configuration & Components

### Role Definitions

The node carries two active roles and one planned role:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Defined & detected | Fast inference for code tasks |
| `bare-metal-inference` | Defined & detected | Runs directly on hardware |
| `code-scout` | Future (planned) | Automated code review/scouting |

Both defined and detected roles match — there is **no configuration drift** on this node. The status block confirms `drift: none` across defined, detected, and future states.

### Services

The node runs a single service:

| Service | Port | Unit | State |
|---|---|---|---|
| `llama-server` | 8080 | (per inventory) | enabled, running |

The `llama-server` service is the sole inference endpoint. It is currently loaded with the `qwen2.5-coder-7b` model, as confirmed by the status block: `:8080 -> qwen2.5-coder-7b`. The service is defined as `enabled` (starts on boot) and detected as `running`, meaning it is both configured and operational.

Unlike `agx-orin`, which runs multiple services (qdrant, raphael-rag, llama-server), maynard is intentionally lean — a single-purpose inference box.

### Model Profile

The `qwen2.5-coder-7b` model is a 7-billion-parameter code-specialized LLM. At this size, it fits comfortably within the GTX 1080 Ti's 11 GB VRAM with room for context windows. This contrasts with `agx-orin`'s `Qwen4-35B-A3B-UD-IQ4_XS` — a much larger model suited for deeper reasoning but requiring more memory bandwidth and compute.

## Deployment & Wiring

### Network Endpoint

The node is registered in the homelab inventory with the following endpoint configuration:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Configured via inventory variable
- **FQDN:** Configured via inventory variable
- **LLM API Port:** `8080` (llama-server)

The node is reachable on the local network at `192.168.1.103`. The llama-server exposes an OpenAI-compatible API on port 8080, making it consumable by any client that speaks the standard LLM API protocol.

### Infrastructure as Code

The node is fully declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. All configuration values use inventory variable interpolation (e.g., `${INVENTORY.maynard-Z170N-Gaming-5.ip}`), meaning the actual values are resolved from `~/homelab-iac/inventory.json`. This keeps the profile portable and avoids hardcoding environment-specific details.

The hardware inventory file `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` captures the low-level hardware details — DIMM slot population, BIOS version, board vendor — sourced from system discovery (likely `dmidecode` or similar).

### Drift Monitoring

The profile tracks three states for every attribute:

- **Defined:** What the operator intends (authoritative)
- **Detected:** What the machine actually reports (read-only, refreshed by discovery)
- **Future:** Planned changes, excluded from drift calculations

For maynard, defined and detected states are fully aligned. The `future` array for services is empty, meaning no additional services are planned beyond the `code-scout` role.

### Comparison with Tier-2 Node

| Attribute | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Services | 1 (llama-server) | 3 (llama, qdrant, rag) |
| Role | Fast tactician | Deep strategist |

The two nodes form a complementary pair: maynard handles quick, code-focused queries with low latency, while agx-orin takes on larger-model reasoning and vector search workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Mini-ITX** | A compact motherboard form factor (17×17 cm), ideal for small builds |
| **Skylake** | Intel's 6th-generation Core CPU architecture (2015–2016) |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference |
| **GDDR5X** | A high-speed GPU memory type used on the GTX 1080 Ti |
| **DDR4** | Fourth-generation double data rate system memory |
| **MT/s**

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:08 AM EST.*
