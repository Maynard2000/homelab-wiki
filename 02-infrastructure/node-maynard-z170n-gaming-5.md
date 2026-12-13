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

Total installed RAM is **16 GB** (2 × 8 GB G.Skill F4-3200C16-8GTZ sticks running at 2133 MT/s). Two slots remain free for future expansion up to 64 GB. The DIMMs are rated for 3200 MT/s but clock down to 2133 MT/s, which is the native maximum supported by the Skylake memory controller on this Z170 platform without XMP profile support on the BIOS.

### Role Classification

The node carries two active roles and one planned:

| Role | Status | Description |
|---|---|---|
| `tier-1-fast-tactician` | Active | Low-latency inference |
| `bare-metal-inference` | Active | No containerization |
| `code-scout` | Future | Automated code review |

Both defined and detected roles match — **zero drift** — meaning the node's observed state aligns perfectly with operator intent.

---

## Configuration & Components

### Service: llama-server

The node runs a single service:

| Property | Value |
|---|---|
| Service name | `llama-server` |
| Port | `8080` |
| Systemd unit | Defined in inventory |
| State | Enabled & running |
| Loaded model | `qwen2.5-coder-7b` |

The `llama-server` process serves the `qwen2.5-coder-7b` model on port 8080. This is the same port convention used across the homelab's inference nodes (`agx-orin` also runs `llama-server` on 8080), providing a consistent API surface for clients.

### Drift Status

The node reports **no drift** across all dimensions:

- **Defined state:** active
- **Detected state:** active
- **Future state:** active
- **Drift:** none

This means every operator-defined role, service, and configuration matches what's actually running on the machine. The discovery pipeline confirms `llama-server` is running on port 8080 with the `qwen2.5-coder-7b` model loaded — exactly as declared.

### Comparison with Tier-2 Node

| Attribute | maynard (Tier-1) | agx-orin (Tier-2) |
|---|---|---|
| CPU | i7-6700K (x86_64) | Jetson AGX Orin |
| GPU | GTX 1080 Ti (11 GB) | Orin nvgpu |
| Model | qwen2.5-coder-7b | Qwen4-35B |
| Services | llama-server | llama + qdrant + RAG |
| Role | Fast tactician | Deep strategist |

The Tier-1 node trades model depth for speed. It runs a smaller, specialized model optimized for code tasks, while the Tier-2 node handles larger models for broader reasoning and also hosts the RAG pipeline (`raphael-rag` on port 8002) and vector database (`qdrant` on port 6333).

---

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|---|---|
| IP address | `192.168.1.103` |
| SSH port | Defined in inventory |
| FQDN | Defined in inventory |
| Inference port | `8080` |

The node is registered in the homelab inventory (`~/homelab-iac/inventory.json`) and referenced throughout `profile_infra.yaml` using variable interpolation (e.g., `${INVENTORY.maynard-Z170N-Gaming-5.ip}`). This keeps sensitive or mutable values in a single source of truth.

### Systemd & Init

The `llama-server` service is managed as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The node's init system is defined in inventory variables. As a bare-metal node (`bare-metal-inference` role), there is no container runtime layer — the inference server runs directly on the host OS.

### Infrastructure as Code

The node is fully declared in the homelab IaC repository (`~/homelab-iac`):

- **Hardware profile:** `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` — captures full hardware inventory including all 4 DIMM slots, BIOS version, and board details.
- **Service & role profile:** `homelab-iac/profile_infra.yaml` — defines roles, services, expected state, and drift tracking.
- **Inventory snapshot:** Last refreshed `2026-12-03T13:50:21Z`.

The state semantics follow a three-tier model: **defined** (operator intent), **detected** (machine-observed reality), and **future** (planned work excluded from drift calculations). This separation allows the homelab to track what *should* be running versus what *is* running, with planned additions not penalized as drift.

### Client Access

Clients reach the inference API at `192.168.1.103:8080`. The `qwen2.5-coder-7b` model is served via the llama-server HTTP API, compatible with OpenAI-style chat completion endpoints. Any homelab client or orchestrator can route code-generation requests to this node for fast turnaround.

---

## Learning Corner: Acronyms (

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 01:28 AM EST.*
