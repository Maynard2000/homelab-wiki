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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The **code-scout** role is listed as future work and is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

Zero drift means the node's observed state matches operator intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` via template variables. The node is marked `registered: true`, confirming it is an active participant in the homelab mesh.

### systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile DRY and environment-agnostic. The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware inventory layer separate from the service/role definitions in `profile_infra.yaml`.

### Inventory Source

All templated values resolve from `~/homelab-iac/inventory.json`. The inventory snapshot date is `2026-12-03T13:50:21Z`. The IaC repo lives at `~/homelab-iac`, and the schema version is `1.0`.

### GPU Considerations

The GTX 1080 Ti provides 11 GB of VRAM, which comfortably fits the `qwen2.5-coder-7b` model (a 7-billion parameter model at typical quantization levels). This makes the node well-suited for its tier-1-fast-tactician role—fast, responsive inference for code tasks without the latency of network hops to other nodes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed rating |
| **VRAM** | Video RAM — memory on a GPU, critical for model loading |
| **systemd** | The init system and service manager on most modern Linux distros |
| **Drift** | Mismatch between defined intent and detected reality; zero drift = perfect alignment |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **LLM** | Large Language Model — AI models that generate and complete text/code |
| **YAML** | Yet Another Markup Language — human-readable config file format |
| **DRY** | Don't Repeat Yourself — principle of avoiding duplication via templates/variables |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:23 PM EST.*
