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
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

Zero drift means the node's observed state matches operator intent exactly. The discovery pipeline has confirmed both role assignments and service state without discrepancy.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and memory speed negotiation details. It serves as the ground truth for hardware discovery and capacity planning.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are templated from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is managed as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit file name is resolved via inventory templating. The service binds to port **8080** and exposes an OpenAI-compatible API endpoint for inference requests.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json          # Runtime values (IP, RAM, OS, etc.)
├── profile_infra.yaml      # Node declarations & service intent
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Hardware discovery snapshot
```

The separation of concerns is clean: `inventory.json` holds mutable runtime facts, `profile_infra.yaml` declares intent and roles, and the hardware YAML captures physical discovery data. Changes to IP or port require updating only `inventory.json`; role or service changes are made in `profile_infra.yaml`.

### Registration & Discovery

The node is marked `registered: true`, confirming it is actively tracked by the homelab's discovery and monitoring pipeline. The snapshot timestamp (`2026-12-03T13:50:21Z`) indicates the last inventory sync.

### Future Expansion Path

With two empty DIMM slots and 64 GB max capacity, memory can be doubled or quadrupled without hardware replacement. The `code-scout` future role would likely require additional model storage or a second model loaded on the GTX 1080 Ti's 11 GB VRAM—feasible for 7B-class models but constraining for larger ones.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU, critical for model inference |
| **systemd** | Linux init system and service manager; handles starting/stopping services |
| **drift** | Discrepancy between declared intent (defined) and observed reality (detected) |
| **tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **code-scout** | Planned role: automated code review or analysis workflows |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-specialized language model from Alibaba's Qwen family |
| **inventory.json** | Central file storing per-node runtime facts (IP, RAM, OS) referenced by templates |
| **profile_infra.yaml** | Master declaration file defining all nodes, their roles, services, and expected state |
|

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:36 PM EST.*
