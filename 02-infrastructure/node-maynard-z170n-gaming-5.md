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
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The **code-scout** role is planned but excluded from drift calculations per the homelab's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's actual running state matches its declared intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network & Access

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic. The node is reachable on the local network at `192.168.1.103`.

### Systemd Integration

The `llama-server` service runs as a systemd unit (the `init` field is templated from inventory, confirming systemd as the init system). The unit name is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing flexibility in unit naming across environments. The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Hardware Detail File

A dedicated hardware profile exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system information including:

- **Vendor/board identification**: Gigabyte Technology Co., Ltd.
- **BIOS version and date**: F5, released 04/25/2016
- **Memory slot topology**: Full DIMM population map with manufacturer codes, part numbers, and speed ratings

This hardware file serves as the source of truth for physical-layer facts, while `profile_infra.yaml` handles logical service and role declarations.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. Any changes to the node's IP, SSH port, or service configuration require updating `inventory.json` and re-running discovery to refresh detected state.

### Comparison with Homelab Peers

Unlike `agx-orin` (which shows drift—defined as active but detected as unreachable), `maynard-Z170N-Gaming-5` is fully operational with no discrepancies. The GTX 1080 Ti provides 11 GB of VRAM, sufficient for the 7B parameter `qwen2.5-coder-7b` model at full precision without quantization trade-offs.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **VRAM** | Video RAM—dedicated memory on a GPU, critical for model inference |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory type used |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot |
| **systemd** | The default init system and service manager on most Linux distributions |
| **drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative config files |
| **LLM** | Large Language Model—the AI model type served by llama-server |
| **bare-metal** | Running directly on physical hardware without a hypervisor or VM layer |
| **tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **code-scout** | Planned future role for automated code review/scouting workflows |
| **quantization** | Reducing model precision (e.g., FP16→INT4) to fit smaller memory budgets |
| **unit** | A systemd unit file defining how a service starts, stops, and restarts |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:48 PM EST.*
