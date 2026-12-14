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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The `loaded_models` status field records the binding as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds—providing a ground-truth hardware inventory separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Field | Source |
|-------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at deploy time from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Systemd Unit

The `llama-server` service runs as a systemd unit (the node's init system is templated via inventory). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments. The unit is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Inference Stack

The node runs `llama-server` directly on bare metal—no containerization layer is indicated for this service. The GTX 1080 Ti provides GPU acceleration for the `qwen2.5-coder-7b` model, which is a 7-billion-parameter code-focused language model. This combination of dedicated GPU and a compact model delivers the low-latency responses expected from a tier-1-fast-tactician.

### IaC Integration

The node participates in the homelab's infrastructure-as-code pipeline:

1. **Inventory** (`inventory.json`) stores raw facts: IP, SSH port, RAM, OS, Docker status.
2. **Hardware YAML** (`hardware/maynard-z170n-gaming-5.yaml`) captures board-level detail.
3. **Profile** (`profile_infra.yaml`) ties hardware, roles, services, and drift status together using templated references.

Discovery refreshes the `detected` fields automatically. The `defined` fields are operator-authored and authoritative. Drift is computed by comparing the two; `future` entries are excluded from this calculation.

### Registration

The node is marked `registered: true`, confirming it is an active, managed member of the homelab fleet. It is not in a pending or decommissioned state.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **IaC** | Infrastructure as Code—managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model—a neural network trained on text data to generate and complete language. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth; higher values mean faster data access. |
| **SSH** | Secure Shell—a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages how services start, stop, and restart. |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format commonly used for configuration files. |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a system. Zero drift means perfect alignment. |
| **Bare metal** | Running software directly on physical hardware without a hypervisor or virtualization layer. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference responses. |
| **Code-scout** | A planned future role for automated code review or scouting workflows (not yet active). |
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM modules inserted into a motherboard. |
| **GPU

---
*Curated by Raphael from Git + RAG on 2026-12-14 01:51 AM EST.*
