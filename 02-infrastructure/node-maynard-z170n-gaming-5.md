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

Defined and detected roles are in full alignment—no role drift exists. The **code-scout** role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. The discovery process has confirmed both the service and the loaded model match what `profile_infra.yaml` declares.

### Hardware Detail File

A dedicated hardware YAML lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—gathered from hardware probing. It complements the higher-level service and role declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Systemd Integration

The `llama-server` service is managed as a systemd unit. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit file name to be defined centrally in the inventory rather than hardcoded. The service is set to `enabled`, ensuring it starts automatically on boot.

### IaC Repository Structure

The node's configuration spans two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware probing data |
| `inventory.json` | Runtime values (IP, RAM, OS) |

The `profile_infra.yaml` file uses a schema version of `1.0` and references an inventory snapshot dated `2026-12-03T13:50:21Z`. The `state_semantics` block defines three categories:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

### GPU & Inference

The GTX 1080 Ti provides the GPU acceleration for inference workloads. With 16 GB of system RAM and the 1080 Ti's VRAM, the node is sized to serve 7B-parameter models like `qwen2.5-coder-7b` entirely in GPU memory, keeping latency low for code completion tasks.

### Comparison with Homelab Peers

| Node | Role | Model | Drift |
|------|------|-------|-------|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | qwen2.5-coder-7b | none |
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B | present |

The maynard node handles fast, tactical code tasks while the AGX Orin serves as the deeper strategist with larger models. The maynard node's zero-drift status contrasts with the AGX Orin's current drift (defined as active but detected as unreachable).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `host.lan`). |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform. |
| **MT/s** | Mega Transfers per second — memory speed metric; higher is faster. |
| **VRAM** | Video RAM — memory on the GPU, used for model weights during inference. |
| **Drift** | Mismatch between what you declared (intent) and what the machine actually reports (reality). |
| **Systemd** | The init system and service manager on most modern Linux distros; controls what starts on boot. |
| **Bare-metal** | Running directly on physical hardware, not inside a VM

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:45 PM EST.*
