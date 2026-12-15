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
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's intent in `profile_infra.yaml` is fully realized on the physical machine. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It complements the higher-level service and role definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `inventory.json` via the `${INVENTORY.*}` templating system. This keeps the profile declarative while allowing environment-specific values to live in a single source of truth.

### Systemd Integration

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing flexibility if the unit is renamed or reorganized. The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### IaC Repository Structure

The node's configuration lives within the `~/homelab-iac` repository:

- **`profile_infra.yaml`** — Top-level node declaration (roles, services, status, drift)
- **`hardware/maynard-z170n-gaming-5.yaml`** — Low-level hardware probe results
- **`inventory.json`** — Runtime-resolved values (IP, ports, OS, RAM)

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last discovery pass refreshed detected state.

### Comparison with Homelab Peers

| Node | Role | GPU | Port |
|------|------|-----|------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | 8080 |
| `agx-orin` | tier-2-deep-strategist | Orin nvgpu | 8080 |

Both nodes expose `llama-server` on port 8080 but serve different model tiers. The maynard node handles fast, tactical code completion; the AGX Orin handles deeper strategic reasoning with a larger model (`Qwen4-35B-A3B`).

### Expansion Path

With two empty DIMM slots and 64 GB max capacity, the node can be upgraded to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1 with matching DDR4 modules. This would support larger models or additional concurrent inference workloads, potentially enabling the planned `code-scout` role without requiring new hardware.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the memory standard used on this board |
| **MT/s** | Mega Transfers per second — memory speed metric; 2133 MT/s means 2133 million data transfers/sec |
| **Drift** | The difference between declared intent (defined) and observed reality (detected); zero drift = perfect alignment |
| **Systemd** | The init system and service manager on most modern Linux distributions; controls what starts on boot |
| **Tier-1-fast-tactician** | Homelab role designation: a node optimized for quick, low-latency responses rather than deep reasoning |
| **Bare-metal inference** | Running AI models directly on physical hardware (no VM or container abstraction layer) |
| **Code-scout** | Planned future

---
*Curated by Raphael from Git + RAG on 2026-12-15 03:15 AM EST.*
