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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The **future** role `code-scout` is excluded from drift calculations per the schema's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

This node is fully aligned: what the operator declared is exactly what the machine reports. No remediation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and speeds—providing a ground-truth hardware inventory separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved through inventory templates:

| Parameter | Template Reference |
|-----------|-------------------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

The resolved IP is `192.168.1.103`. SSH access and FQDN are managed centrally in `inventory.json`.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the `init` field is templated from inventory, but the unit-based service definition implies systemd). The unit name itself is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the declaration DRY and environment-portable.

### Registration & Discovery

The node is marked `registered: true`, meaning it participates in automated discovery cycles. The discovery process populates the `detected` fields—roles, services, status, and loaded models—by probing the live machine. This enables continuous drift detection without manual verification.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All templated values resolve against this snapshot, ensuring consistency across the IaC repository.

### Comparison with Homelab Peers

Unlike `agx-orin` (which shows drift—defined as active but detected as unreachable), `maynard-Z170N-Gaming-5` is healthy and fully operational. It serves as a reliable reference node in the cluster.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used on this board |
| **MT/s** | Mega Transfers per second — memory speed metric (often loosely called MHz) |
| **GPU** | Graphics Processing Unit — the GTX 1080 Ti accelerates model inference |
| **Drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`) |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **YAML** | Yet Another Markup Language — human-readable config format used throughout the IaC repo |
| **Tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting tasks |
| **Schema version** | Version tag (`1.0`) ensuring config files are parsed correctly by tooling |
| **Inventory snapshot** | A timestamped capture of all node facts, used to resolve template variables |
| **G.Skill F4-3200C16-8GTZ** | The RAM module part number; rated 3200 MT/s but clocked at 2133 by the Z170 platform |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:44 PM EST.*
