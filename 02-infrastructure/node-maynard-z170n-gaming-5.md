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

The board has 4 [DIMM](#learning-corner-acronyms-tlas--key-concepts) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined (intent) | tier-1-fast-tactician, bare-metal-inference |
| Detected (reality) | tier-1-fast-tactician, bare-metal-inference |
| Future (planned) | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node declares one service:

| Property | Defined | Detected |
|----------|---------|----------|
| Name | llama-server | llama-server |
| Port | (from inventory) | 8080 |
| Unit | (from inventory) | — |
| State | enabled | running |
| Model | — | qwen2.5-coder-7b |

The port and unit name are templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` and `.unit`), allowing centralized management. The detected state confirms the service is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → qwen2.5-coder-7b |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the machine. The `loaded_models` field confirms the model is resident in memory and ready to serve requests.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI/SMBIOS data including vendor strings, BIOS version, full memory slot inventory with part numbers, and configured speeds. It serves as the ground-truth hardware reference separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | 192.168.1.103 |
| SSH Port | (from inventory) |
| FQDN | (from inventory) |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The LLM inference API is exposed on port **8080**, consistent with the homelab-wide convention where `llama-server` instances listen on this port across nodes (e.g., `agx-orin` also uses 8080).

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it should start automatically on boot. The systemd unit name is templated from inventory, following the homelab pattern of `<service-name>.service`. The detected state confirms it is currently `running`.

### Inventory Integration

All node-specific values flow from `~/homelab-iac/inventory.json` through template variables. This design means:

- Changing the node's IP, SSH port, or service port requires editing only `inventory.json`
- The `profile_infra.yaml` declaration remains stable across infrastructure changes
- The hardware YAML provides read-only discovery data, not operator intent

### Drift Detection

The homelab's state model uses three categories:

1. **Defined** — operator-authored intent (authoritative)
2. **Detected** — machine-observed reality (read-only, refreshed by discovery)
3. **Future** — planned work (excluded from drift calculations)

For `maynard-Z170N-Gaming-5`, defined and detected are in perfect alignment. No remediation playbooks are needed.

### Comparison with agx-orin

| Node | GPU | Model | Role |
|------|-----|-------|------|
| maynard-Z170N-Gaming-5 | GTX 1080 Ti | qwen2.5-coder-7b | tier-1-fast-tactician |
| agx-orin | Orin (nvgpu) | Qwen4-35B-A3B | tier-2-deep-strategist |

The maynard node handles fast, lightweight code tasks while `agx-orin` serves the larger strategic model. Both expose their LLM APIs on port 8080 but serve different model tiers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — current mainstream memory standard |
| **MT/s** | Mega Transfers per second — measures memory bandwidth (one transfer per clock cycle) |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots |
| **DMI/SMBIOS** | Desktop Management Interface / System Management BIOS — standards for reporting hardware info to software |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this host |
| **LLM** | Large Language Model — AI model capable of generating and completing text/code |
| **Drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Homelab role

---
*Curated by Raphael from Git + RAG on 2026-12-23 05:01 PM EST.*
