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
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model loaded | `qwen2.5-coder-7b` |

The service is defined once in `profile_infra.yaml` with a templated port and unit name. Discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded—matching intent exactly.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The **code-scout** role is aspirational and excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches the operator-authored intent. No remediation is needed.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved through inventory templates:

- **Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH Port**: templated from inventory
- **FQDN**: templated from inventory

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the `init` field is templated via inventory, confirming systemd as the init system). The unit name itself is also templated, allowing flexible naming across the fleet while maintaining a single source of truth in `profile_infra.yaml`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware inventory layer separate from the service/role definitions in `profile_infra.yaml`.

### Registration

The node is marked `registered: true`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. It participates in automated state reconciliation alongside other fleet nodes like `agx-orin` and `orin-nano`.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom to double its RAM (to 32 GB) by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would enable serving larger models or running additional inference workloads without hardware replacement.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory type used on this board |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **Drift** | The difference between defined intent (what you declared) and detected reality (what the machine actually reports) |
| **Tier-1-fast-tactician** | Role designation for a low-latency, quick-response inference node handling fast tasks |
| **Bare-metal inference** | Running AI model inference directly on physical hardware rather than in a container or VM |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **IaC** | Infrastructure as Code—managing systems through declarative config files rather than manual setup |
| **Systemd** | The init system and service manager used on most modern Linux distributions |
| **llama-server** | The inference server process serving language models (from the llama.cpp project) |
| **qwen2.5-coder-7b** | A 7-billion parameter code-focused language model from the Qwen family |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU with 11 GB VRAM, used here for model acceleration |
| **Inventory** | The `inventory.json` file serving as the single source of truth for node-specific values like IPs and ports |

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:49 AM EST.*
