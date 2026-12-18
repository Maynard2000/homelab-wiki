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
| State | enabled |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is actively **running** on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the operator's declared intent matches machine-observed reality exactly. This node is healthy and requires no remediation.

### Hardware Detail File

A dedicated hardware YAML lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. It captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers. This file serves as the ground truth for hardware discovery and is separate from the service-level declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are templated from `inventory.json`, keeping the profile file portable across environments.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, ensuring it starts automatically at boot via the node's init system (templated as `${INVENTORY.maynard-Z170N-Gaming-5.init}`).

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json              # Source of truth for templated values
├── profile_infra.yaml          # Node declarations, roles, services
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Low-level hardware specs
```

The inventory snapshot date is **2026-12-03T13:50:21Z**, indicating the last full discovery refresh. The `iac_repo` path is `~/homelab-iac`, and the schema version is `1.0`.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only compute node currently showing zero drift and confirmed active status. The AGX Orin, by contrast, is detected as unreachable with drift present.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `host.lan`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that boots the hardware before the OS loads |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **drift** | The gap between what you declared (intent) and what the machine actually reports (reality) |
| **tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or cloud abstraction |
| **code-scout** | Planned future role for automated code review and scouting workflows |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family |
| **GGUF** | A model file format optimized for CPU/GPU inference

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:10 AM EST.*
