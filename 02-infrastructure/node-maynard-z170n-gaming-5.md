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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined as `enabled` in the IaC profile, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |

Zero drift means the node's observed state matches the operator-authored intent exactly. No remediation is required.

## Deployment & Wiring

### Network & Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` at deploy time via template variables. The `llama-server` API is exposed on port **8080**, making it accessible to other homelab nodes and services for inference requests.

### Systemd Integration

The service unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), following the homelab convention of centralizing unit naming in `inventory.json`. The node's init system is also templated (`${INVENTORY.maynard-Z170N-Gaming-5.init}`), allowing the same IaC profile to work across different init systems if hardware is swapped.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI vendor info, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers. It serves as the ground-truth hardware reference separate from the role/service definitions in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All template variables resolve against this snapshot, ensuring reproducible deployments.

### Comparison with Homelab Peers

| Node | Role | GPU | Port |
|------|------|-----|------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | 8080 |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | 8080 |

Both nodes run `llama-server` on port 8080 but serve different model tiers. The maynard node handles fast, tactical code tasks while the AGX Orin handles deeper strategic inference.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used here |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **FQDN** | Fully Qualified Domain Name — the complete hostname (e.g., `host.domain.tld`) |
| **Drift** | Mismatch between defined intent and detected reality; "none" means perfect alignment |
| **Tier-1-fast-tactician** | Role label for a node optimized for quick, low-latency inference responses |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting (not yet active) |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system |
| **DMI** | Desktop Management Interface — standardized hardware identification data from the BIOS |
| **State semantics** | Rules defining how `defined`, `detected`, and `future` states interact for drift calculation |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:05 AM EST.*
