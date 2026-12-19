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
| Unit | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It serves as the ground truth for physical inventory and feeds into the templated `memory_gb` and other fields in `profile_infra.yaml`.

## Deployment & Wiring

### Network & Access

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY...ssh_port}` |
| FQDN | `${INVENTORY...fqdn}` |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access is configured via the inventory-defined port. The `llama-server` API is exposed on port 8080 for inference requests.

### Systemd Unit

The service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The node's init system is declared in inventory and confirmed as the active init. The unit is set to `enabled`, ensuring the inference server starts automatically on boot without manual intervention.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory source:** `~/homelab-iac/inventory.json` provides all templated values (IP, RAM, OS, ports, units).
2. **Profile declaration:** `profile_infra.yaml` defines intent—roles, services, expected state.
3. **Hardware probe:** `hardware/maynard-z170n-gaming-5.yaml` captures physical specs.
4. **Discovery:** Automated detection refreshes the `detected` fields, comparing against `defined` to calculate drift.

The inventory snapshot date is `2026-12-03T13:50:21Z`, indicating the last full reconciliation pass.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node can be upgraded to 32 GB or 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would enable serving larger models or running multiple models concurrently. The GTX 1080 Ti (11 GB VRAM) currently constrains model size to the 7B parameter class; larger models would require CPU offloading or a GPU upgrade.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model loading |
| **LLM** | Large Language Model — AI model that generates text/code |
| **API** | Application Programming Interface — how other services call this node |
| **Drift** | Mismatch between defined intent and detected reality on a node |
| **Systemd** | Linux init system and service manager |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM |
| **Tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **Code-scout** | Planned role: automated code review/scouting agent |
| **Schema version** | Version tag on the profile format ensuring backward-compatible parsing |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:06 PM EST.*
