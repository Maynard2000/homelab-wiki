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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, ensuring it starts on boot. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's declared intent in `profile_infra.yaml` aligns exactly with what discovery finds on the machine.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `inventory.json` → `.ip` |
| SSH port | `inventory.json` → `.ssh_port` |
| FQDN | `inventory.json` → `.fqdn` |
| LLM port | 8080 (hardcoded in detection) |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Integration

The `llama-server` service runs as a systemd unit (the `init` field is templated from inventory). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing flexibility across environments while maintaining a single source of truth.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a hardware inventory layer separate from the service/role declarations in `profile_infra.yaml`.

### Registration & Discovery

The node is marked `registered: true`, meaning it participates in automated discovery cycles. Discovery populates the `detected` fields (roles, services, status) which are then compared against `defined` fields to calculate drift. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) indicates the last full reconciliation.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom for memory upgrades. The GTX 1080 Ti (11 GB VRAM) comfortably fits the 7B-parameter `qwen2.5-coder-7b` model. Future model upgrades or the `code-scout` role may require larger models or additional services, at which point memory and GPU capacity should be re-evaluated.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.local`) |
| **DDR4** | Double Data Rate 4 SDRAM—current-generation RAM standard; speed measured in MT/s (mega-transfers per second) |
| **MT/s** | Mega-Transfers per Second—measures memory bus throughput; higher = faster data access |
| **VRAM** | Video RAM—memory on a GPU, critical for loading large ML models entirely on-device |
| **Drift** | Discrepancy between declared intent (`defined`) and observed reality (`detected`); zero drift = perfect alignment |
| **Bare-metal** | Software running directly on hardware without a hypervisor or container layer |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **DIMM** | Dual Inline Memory Module—the physical RAM stick form factor used in desktop/laptop motherboards |
| **Systemd unit** | A service managed by systemd, Linux's init system; units define how daemons start, stop, and restart |
| **IaC** | Infrastructure as Code—declaring server configuration in version-controlled files rather than manual setup |
| **Schema version** | Version tag on `profile_infra.yaml` ensuring parsers handle the file format correctly |
| **Inventory snapshot** | Timestamped capture of all node states, used as the baseline for drift detection |

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:06 PM EST.*
