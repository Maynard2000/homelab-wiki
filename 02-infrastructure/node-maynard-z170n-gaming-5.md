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

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The `loaded_models` status field records the binding as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. The discovery process has confirmed both roles and the running service without discrepancy.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details including manufacturer codes and part numbers. It serves as the ground-truth hardware inventory separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Field | Source |
|-------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at deploy time from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Wiring

The `llama-server` service is configured as a systemd unit (state: `enabled`), meaning it starts on boot. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the inventory file to define the exact unit name without hardcoding it in the profile.

The service listens on port **8080**, which is the standard LLM inference port used across the homelab (the `agx-orin` node also uses 8080 for its `llama-server`). This consistency simplifies client-side routing—callers target different IPs but the same port.

### Registration & Discovery

The node is marked `registered: true`, meaning it is actively tracked by the homelab's discovery pipeline. Discovery refreshes the `detected` fields (roles, services, status) by querying the live machine. The `defined` fields represent operator intent and are authoritative; `detected` fields are read-only observations.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json              # Runtime values (IP, RAM, OS, etc.)
├── profile_infra.yaml          # Node roles, services, drift status
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Low-level hardware specs
```

The separation keeps hardware facts (which change rarely) distinct from service/role definitions (which evolve with workload needs). The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the current state was captured.

### Future Expansion

Two empty DIMM slots allow RAM upgrades up to 64 GB total. The planned `code-scout` role would likely require additional model loading or companion services, which the current 16 GB configuration may not support—making memory expansion a prerequisite for that role.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that boots the hardware before the OS loads |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | Discrepancy between defined (intended) state and detected (actual) state |
| **bare-metal** | Running directly on physical hardware without a hypervisor or VM |
| **tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **code-scout** | Planned future role for automated code review/scouting workflows |
| **llama-server** | The inference server binary (from

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:05 AM EST.*
