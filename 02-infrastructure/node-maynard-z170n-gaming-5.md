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

The service is defined with a templated unit name and port, resolved at runtime from the inventory. The detected state confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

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
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed runtime state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details including manufacturer codes and part numbers—providing a hardware-level source of truth separate from the service-oriented `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are templated from `inventory.json`, allowing centralized management. The node is reachable on the local network at `192.168.1.103`.

### Systemd Service

The `llama-server` service is managed as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit name is resolved from inventory at deploy time. The service exposes an OpenAI-compatible API on port 8080, serving the `qwen2.5-coder-7b` model for code-focused inference.

### Inventory Source

The node's configuration flows through a single source of truth:

```
~/homelab-iac/inventory.json
        ↓ (template resolution)
~/homelab-iac/profile_infra.yaml
        ↓ (node declaration)
maynard-Z170N-Gaming-5 node block
```

The inventory snapshot date is `2026-12-03T13:50:21Z`. All `${INVENTORY.*}` references resolve against this snapshot, ensuring consistent configuration across the homelab.

### Registration

The node is marked `registered: true`, confirming it is an active, managed member of the homelab fleet. It participates in discovery and drift detection cycles alongside other nodes like `agx-orin` and `orin-nano`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot |
| **DDR4** | Double Data Rate 4—generation of SDRAM memory standard |
| **MT/s** | Mega Transfers per second—memory speed rating |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick |
| **GPU** | Graphics Processing Unit—specialized processor for parallel compute tasks |
| **LLM** | Large Language Model—AI model capable of generating and completing text/code |
| **SSH** | Secure Shell—protocol for encrypted remote terminal access |
| **API** | Application Programming Interface—how programs communicate over the network |
| **Drift** | Mismatch between defined (intended) state and detected (actual) state |
| **Systemd** | Init system and service manager for Linux; manages unit files |
| **Unit** | A systemd-managed service, timer, or other resource |
| **IaC** | Infrastructure as Code—managing infrastructure through declarative config files |
| **Tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization |
| **Code-scout** | Planned future role: automated code review/scouting workflows |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:54 PM EST.*
