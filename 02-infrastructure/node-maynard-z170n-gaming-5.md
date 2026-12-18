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
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 serving the `qwen2.5-coder-7b` model. The loaded model is reported as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the machine's observed state matches the operator-authored intent exactly.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values resolve from `~/homelab-iac/inventory.json` at deployment time. The node is reachable on the local network at `192.168.1.103`.

### Systemd Service

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled` state, meaning it starts automatically on boot. The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}` in the inventory.

### Infrastructure as Code

The node's hardware details are also captured in a dedicated hardware file at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which records:

- System vendor and product name (Gigabyte Z170N-Gaming 5)
- BIOS version and date
- Full memory slot topology with manufacturer, part numbers, and speeds

This dual-file approach separates **service/role intent** (`profile_infra.yaml`) from **hardware discovery data** (dedicated YAML), enabling independent updates to each concern.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, providing a point-in-time reference for all templated values across the homelab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes |
| **LLM** | Large Language Model — AI models capable of generating and completing text/code |
| **MT/s** | Mega Transfers per second — memory speed rating indicating data bandwidth |
| **RAG** | Retrieval-Augmented Generation — technique combining retrieval with generation for better AI responses |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines |
| **TLA** | Three-Letter Acronym — shorthand abbreviation formed from initial letters |
| **Drift** | Discrepancy between defined (intended) state and detected (actual) state of a system |
| **DIMM** | Dual In-line Memory Module — physical RAM stick inserted into motherboard slots |
| **x86_64** | 64-bit processor architecture standard used by Intel and AMD desktop/server CPUs |
| **Bare-metal** | Software running directly on hardware without a hypervisor or virtualization layer |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system and service manager |

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:49 PM EST.*
