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
| Unit file | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit reference in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

This node is fully converged: operator intent matches machine reality.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` runs as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit file name is templated via inventory, allowing flexibility across environments. The service binds to port **8080** and serves the `qwen2.5-coder-7b` GGUF model.

### Hardware Detail File

A dedicated hardware spec file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This captures low-level system facts—board vendor, BIOS version, DIMM slot population, memory speeds—discovered via hardware probing. It serves as the ground truth for physical inventory and feeds into the templated `memory_gb` and other hardware fields in `profile_infra.yaml`.

### IaC Repository Layout

```
~/homelab-iac/
├── inventory.json              # Runtime values (IP, ports, RAM, etc.)
├── profile_infra.yaml          # Declarative node definitions
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Probed hardware specs
```

The separation of concerns is clean: `inventory.json` holds mutable facts, `profile_infra.yaml` defines intent, and `hardware/` stores discovery output. Drift detection compares defined vs. detected states across all registered nodes.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. Unregistered nodes (like `agx-orin` in this cluster) are excluded from active monitoring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the current standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — memory speed metric (often loosely called MHz) |
| **GGUF** | GPT-Generated Unified Format — the file format used by llama.cpp for quantized model weights |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) |
| **Tier-1-fast-tactician** | Role label for a node optimized for fast, low-latency inference (as opposed to deep/slow reasoning) |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization |
| **Code-scout** | Planned future role for automated code review or code-quality scouting workflows |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling startup/shutdown |
| **Schema version** | A version tag (`1.0`) in `profile_infra.yaml` ensuring config files are parsed correctly |
| **Inventory snapshot** | A timestamped capture of the inventory state (`2026-12-03T13:50:21Z`) for reproducibility |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:50 PM EST.*
