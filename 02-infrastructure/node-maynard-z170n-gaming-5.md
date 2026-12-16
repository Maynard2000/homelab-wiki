# Compute Node: maynard-Z170N-Gaming-5

## Purpose & Architecture

`maynard-Z170N-Gaming-5` (`192.168.1.103`) is a bare-metal inference node serving as the homelab's **tier-1-fast-tactician**. It delivers low-latency language model responses optimized for code generation and completion tasks. A planned future role as **code-scout** suggests expansion into automated code review or scouting workflows.

The node runs a single primary service—`llama-server`—on port **8080**, currently serving the `qwen2.5-coder-7b` model. It is registered, active, and shows **zero drift** between defined intent and detected reality.

### Hardware Platform

| Component | Specification |
|-----------|--------------|
| Motherboard | Gigabyte Z170N-Gaming 5 |
| CPU | Intel Core i7-6700K @ 4.00 GHz |
| Architecture | x86_64 |
| GPU | NVIDIA GeForce GTX 1080 Ti |
| BIOS | F5 (04/25/2016) |

### Memory Configuration

The board has 4 DIMM slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 MT/s but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker status.

### Service Definition

| Property | Value |
|----------|-------|
| Service name | `llama-server` |
| Port | 8080 |
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined as a systemd unit (templated from inventory) and is set to `enabled` at boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

All defined roles match detected reality—no role drift. The `code-scout` role is aspirational and excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Dimension | Defined | Detected | Drift |
|-----------|---------|----------|-------|
| Status | active | active | none |
| Roles | 2 defined | 2 detected | none |
| Services | llama-server | llama-server | none |
| Model | — | qwen2.5-coder-7b | — |

This node is fully converged. The `drift: none` status means every operator-authored intent is satisfied by machine-observed reality.

## Deployment & Wiring

### Network & Endpoint

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated from inventory |
| FQDN | Templated from inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` exposes an OpenAI-compatible API on port 8080, making it consumable by any client that speaks the standard chat completions protocol.

### Systemd Integration

The `llama-server` service is managed as a systemd unit. The unit file name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the inventory to define the exact unit name. The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Infrastructure-as-Code Pipeline

1. **Inventory source**: `~/homelab-iac/inventory.json` holds the raw facts (IP, RAM, OS, ports).
2. **Hardware YAML**: `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` captures low-level hardware discovery (DIMM slots, BIOS version, board vendor).
3. **Profile declaration**: `profile_infra.yaml` ties everything together—roles, services, status, and drift—using template references into the inventory.
4. **Discovery refresh**: A discovery process populates the `detected` fields. When `detected` matches `defined`, drift is `none`.

### GPU & Model Fit

The GTX 1080 Ti provides 11 GB of VRAM. The `qwen2.5-coder-7b` model (7 billion parameters) fits comfortably within this budget at typical quantization levels, enabling full GPU offload and low-latency inference. This pairing is what makes the node viable as a **tier-1-fast-tactician**—speed-optimized rather than depth-optimized.

### Expansion Path

Two empty DIMM slots allow RAM expansion up to 64 GB. The `code-scout` future role may require larger context windows or additional models, which could benefit from increased memory. No future services are currently defined (`future: []`), so the node's service footprint is expected to remain single-service until that role is activated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks that plug into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the current mainstream type of system memory. |
| **MT/s** | Mega Transfers per second—the speed rating for memory; 2133 MT/s means 2133 million data transfers per second. |
| **VRAM** | Video RAM—dedicated memory on a GPU, used for model weights and inference buffers. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name resolving to a specific host (e.g., `maynard.homelab.local`). |
| **IaC** | Infrastructure as Code—the practice of managing servers through declarative config files rather than manual setup. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state). Zero drift means perfect convergence. |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles starting, stopping, and enabling services at boot. |
| **Tier-1-fast-tactician** | A homelab role designation meaning this node prioritizes speed and low latency over model depth or breadth. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review, analysis, or scouting workflows. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:56 AM EST.*
