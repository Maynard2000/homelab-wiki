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
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | qwen2.5-coder-7b |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 serving `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**. All three status dimensions (defined, detected, future) are `active`, and the `drift` field is explicitly `none`. This means the operator's declared intent matches the machine-observed reality exactly.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| Inference API | Port 8080 |

The node is registered (`registered: true`) and reachable on the local network. The inference endpoint is accessible at `192.168.1.103:8080`.

### Service Management

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments. The service is set to `enabled` state, meaning it starts on boot.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline through two key files:

1. **`profile_infra.yaml`** — Declares the node's roles, services, hardware specs, and drift status. Uses `${INVENTORY.*}` templating to avoid hardcoding environment-specific values.
2. **`hardware/maynard-z170n-gaming-5.yaml`** — Stores low-level hardware discovery data (DMI/SMBIOS details, DIMM slot population, BIOS version). This file is machine-generated from hardware probing.

The inventory snapshot date is `2026-12-03T13:50:21Z`, and the schema version is `1.0`.

### State Semantics

Per the homelab's state model:

- **Defined** — Operator-authored intent; authoritative.
- **Detected** — Machine-observed reality; read-only, refreshed by discovery.
- **Future** — Planned work; excluded from drift calculations.

This node currently has no future services or future status changes declared (`future: []` for services, `future: active` for status).

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only compute node currently reporting zero drift, making it the most reliable inference endpoint in the cluster.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **DMI/SMBIOS** | Desktop Management Interface / System Management BIOS — standards for hardware identification data |
| **Drift** | Discrepancy between declared intent (defined) and actual observed state (detected) |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI model inference directly on hardware without containerization |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system |
| **Templating** | Using `${VARIABLE}` placeholders resolved at runtime from an inventory source |
| **Schema version** | A version tag on config files ensuring parsers handle structure correctly |
| **Inventory snapshot** | A timestamped capture of all node configuration data at a point in time |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:03 PM EST.*
