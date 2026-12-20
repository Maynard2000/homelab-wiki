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
| Service | `llama-server` |
| Port | 8080 |
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State | enabled |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled` in the profile, and detection confirms it is actively running on port 8080 serving the `qwen2.5-coder-7b` model. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

This node is fully converged. The operator's declared intent matches machine-observed reality with no discrepancies.

## Deployment & Wiring

### Network & Access

| Parameter | Source |
|-----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API | port 8080 |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Unit

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing flexibility across environments. The service is set to `enabled`, meaning it starts automatically on boot.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, DIMM slot population, memory speeds—discovered via hardware probing. It serves as the ground truth for physical inventory and feeds into the templated `memory_gb` and other hardware fields in `profile_infra.yaml`.

### IaC Repository Layout

```
~/homelab-iac/
├── inventory.json              # Runtime values (IP, ports, RAM)
├── profile_infra.yaml          # Node declarations & roles
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Hardware probe results
```

The separation of concerns is clean: `inventory.json` holds mutable runtime facts, `profile_infra.yaml` holds declarative intent, and `hardware/` holds discovered physical specs. This three-layer approach means hardware changes are detected independently of role or service changes.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin nvgpu | present |

Unlike `agx-orin` (which is unreachable and has drift), `maynard` is fully operational and converged. It serves as a reliable fast-path inference endpoint in the homelab's multi-tier architecture.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `host.lan`) |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the current standard RAM type for this platform |
| **MT/s** | Mega Transfers per second—memory speed metric |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before OS boot |
| **Drift** | Discrepancy between declared intent (`defined`) and observed reality (`detected`) |
| **Tier-1-fast-tactician** | Role designation for a low-latency, quick-response inference node |
| **Bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **LLM** | Large Language Model—AI model capable of text generation and code completion |
| **Systemd** | The init system and service manager for most modern Linux distributions |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU with 11 GB VRAM

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:50 PM EST.*
