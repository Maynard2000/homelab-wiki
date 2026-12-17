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
| Unit file | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined as a systemd unit (templated via inventory) and set to `enabled`, meaning it starts on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

This node is fully aligned: what the operator declared is exactly what the machine reports. No remediation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth hardware inventory separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service runs as a systemd unit. The unit name is templated via inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), allowing the same profile to work across nodes with different unit naming conventions. The service is:

- **Enabled** — starts automatically at boot
- **Running** — confirmed by detection
- **Listening on port 8080** — serving `qwen2.5-coder-7b`

### Inventory Source

The IaC repository lives at `~/homelab-iac`. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) indicates the last time machine-observed state was refreshed. The `profile_infra.yaml` schema version is `1.0`.

### Registration

The node is marked `registered: true`, meaning it is actively tracked in the homelab inventory and subject to drift detection. Contrast this with `agx-orin`, which is `registered: false` and currently `unreachable`.

### Future Expansion

Two DIMM slots are empty, offering up to 48 GB of additional DDR4 capacity. The planned `code-scout` role may benefit from increased memory for larger context windows or multiple model instances. The GTX 1080 Ti (11 GB VRAM) comfortably hosts the current 7B-parameter model but would constrain larger models.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **systemd** | The init system and service manager on most modern Linux distros |
| **drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **bare-metal** | Running directly on hardware without a hypervisor or VM |
| **tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **code-scout** | Planned role: automated code review/scouting agent |
| **YAML** | Yet Another Markup Language — human-readable config format |
| **GPU** | Graphics Processing Unit — parallel compute hardware used for AI inference |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:20 PM EST.*
