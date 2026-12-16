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

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed reality matches the operator-authored intent exactly. The discovery process has confirmed both role assignments and service state without discrepancy.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds. It serves as the ground truth for hardware discovery and feeds into the templated inventory references used by `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit file path to be managed centrally. The service is set to `enabled`, ensuring it starts automatically on boot.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All `${INVENTORY.*}` references resolve against this snapshot. Any changes to the node's IP, SSH port, or service configuration require updating `inventory.json` and re-running discovery to propagate.

### Comparison with Cluster Peers

Unlike `agx-orin` (which shows drift—defined active but detected unreachable), `maynard-Z170N-Gaming-5` is fully healthy. Both nodes run `llama-server` on port 8080, but maynard serves `qwen2.5-coder-7b` while agx-orin serves `Qwen4-35B-A3B-UD-IQ4_XS`. The maynard node's GTX 1080 Ti (11 GB VRAM) constrains it to smaller models compared to the AGX Orin's larger deployment.

### Expansion Path

Two empty DIMM slots allow memory upgrades up to 64 GB total. The existing G.Skill modules are rated for 3200 MT/s but currently clocked at 2133 MT/s—a platform limitation of the Z170 chipset. Adding RAM could enable larger model loading if the GPU VRAM ceiling is bypassed via CPU offloading.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `maynard.local`). |
| **VRAM** | Video RAM—dedicated memory on a GPU, critical for model inference size limits. |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor for desktop boards. |
| **MT/s** | Mega Transfers per second—memory speed rating; 2133 MT/s is DDR4-2133. |
| **Drift** | Discrepancy between defined intent (what should be) and detected reality (what is). Zero drift = perfect alignment. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files for auto-start. |
| **Unit** | A systemd configuration file defining a service, its dependencies, and startup behavior. |
| **Bare-metal** | Running directly on physical hardware without a hypervisor or container layer. |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node. |
| **Code-scout** | Planned future role for automated code review or scouting workflows. |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative config files rather than manual setup. |
| **LLM** | Large Language Model—AI models trained on text

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:01 PM EST.*
