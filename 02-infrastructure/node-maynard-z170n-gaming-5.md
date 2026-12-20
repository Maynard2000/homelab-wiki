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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift exists. The `code-scout` role is listed under `future`, meaning it is excluded from drift calculations and represents planned but unimplemented work.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches exactly what discovery has observed on the machine. This is the ideal state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds. It serves as the ground truth for hardware discovery and feeds into the templated inventory references used by `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` via template variables. The node is marked `registered: true`, confirming it is an active, known participant in the homelab network.

### Service Wiring

The `llama-server` service listens on port **8080**. This is the standard LLM inference port used across the homelab (the `agx-orin` node also uses 8080 for its `llama-server` instance). The service unit name is templated through the inventory, allowing consistent naming across nodes while keeping node-specific values centralized in `inventory.json`.

### Inventory & IaC Structure

The node's configuration follows the homelab's standard pattern:

1. **`inventory.json`** — stores node-specific values (IP, SSH port, RAM, OS, service ports/units)
2. **`profile_infra.yaml`** — declares roles, services, and status using `${INVENTORY.*}` templates
3. **`hardware/*.yaml`** — captures hardware discovery data (DIMMs, BIOS, board info)

This separation keeps sensitive or variable data in the inventory while maintaining a readable, declarative profile for each node.

### State Semantics

Per the `profile_infra.yaml` schema:

- **Defined** — operator-authored intent; authoritative
- **Detected** — machine-observed reality; read-only, refreshed by discovery
- **Future** — planned work; excluded from drift calculations

For `maynard-Z170N-Gaming-5`, defined and detected states are fully synchronized. The `future` array for services is empty, indicating no planned service additions beyond the `code-scout` role.

### Model Serving

The node currently serves `qwen2.5-coder-7b` via `llama-server` on port 8080. This is a 7-billion parameter model specialized for code tasks, fitting comfortably within the GTX 1080 Ti's 11 GB VRAM. The model choice aligns with the node's tier-1-fast-tactician role—prioritizing speed and code-specific capability over breadth.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Homelab role: low-latency, fast-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization |
| **Code-scout** | Planned future role for automated code review/scouting |
| **LLM** | Large Language Model — AI model for text/code generation |
| **Systemd unit** | A service definition file managed by systemd (Linux init system) |
| **Schema version** | Version tag on config files ensuring compatibility between tooling and data format |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:53 PM EST.*
