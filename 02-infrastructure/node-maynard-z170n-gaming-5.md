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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift. The **code-scout** role is planned but excluded from drift calculations per the homelab's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |

This node is fully converged. The operator's intent matches machine-observed reality across all dimensions: registration, roles, service state, and loaded models.

## Deployment & Wiring

### Network & Access

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit file path to be adjusted per environment without editing the profile directly.

The service is set to `enabled` state, ensuring it starts automatically on boot. Detection confirms the service is in a `running` state with the `qwen2.5-coder-7b` model loaded and serving on port 8080.

### Hardware Data Source

Detailed hardware specs (memory slots, BIOS version, board vendor) are captured in `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file provides the low-level hardware inventory that complements the higher-level service and role definitions in `profile_infra.yaml`.

### Registration & Discovery

The node is marked `registered: true` in the profile, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) reflects the last full snapshot across all nodes.

### GPU Considerations

The NVIDIA GeForce GTX 1080 Ti provides the acceleration for inference workloads. With 16 GB of system RAM and the 1080 Ti's VRAM, the node is sized appropriately for 7B-parameter models like `qwen2.5-coder-7b`. The two empty DIMM slots offer headroom for future model size increases if needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform. |
| **MT/s** | Mega Transfers per second — measures memory data rate. |
| **Drift** | Discrepancy between defined (intent) and detected (reality) state. |
| **Systemd** | The init system and service manager for most modern Linux distributions. |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM layer. |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node. |
| **Code-scout** | Planned future role for automated code review/scouting workflows. |
| **IaC** | Infrastructure as Code — declaring infrastructure in version-controlled files. |
| **LLM** | Large Language Model — the AI model class served by `llama-server`. |
| **7B** | 7 billion parameters — the size class of the `qwen2.5-coder-7b` model. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:03 AM EST.*
