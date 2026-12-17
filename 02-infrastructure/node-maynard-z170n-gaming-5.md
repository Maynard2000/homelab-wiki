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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the operator's declared intent matches machine-observed reality exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103`. SSH port and FQDN are resolved from `inventory.json` at runtime via template variables. The node is marked `registered: true`, confirming it is an active participant in the homelab mesh.

### Systemd Service

The `llama-server` service runs as a systemd unit (the exact unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is configured as `enabled`, ensuring it starts automatically on boot. The init system for this node is declared in inventory and resolved at deployment time.

### Hardware Detail File

A dedicated hardware YAML file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware-level source of truth separate from the service-level `profile_infra.yaml`.

### Inventory Source

All templated values resolve from `~/homelab-iac/inventory.json`. The inventory snapshot date is `2026-12-03T13:50:21Z`. The IaC repository root is `~/homelab-iac`.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only node in the current inventory with zero drift, making it the most reliable inference endpoint in the cluster.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **YAML** | Yet Another Markup Language — human-readable config format used throughout the homelab |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used on this board |
| **MT/s** | Mega Transfers per second — measures memory speed (roughly equivalent to MHz) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **GPU** | Graphics Processing Unit — a specialized processor used here for AI inference acceleration |
| **Drift** | The gap between what the operator declared (intent) and what the machine actually reports (reality) |
| **Bare-metal** | Running directly on physical hardware, not inside a virtual machine or container |
| **Tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review and scouting tasks |
| **llama-server** | A lightweight HTTP server that runs LLMs locally and exposes an API for inference |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model fine-tuned for code generation tasks |
| **Inventory** | A JSON file (`inventory.json`) storing per-node facts that template variables resolve against |
| **Template variable** | A `${...}` placeholder in YAML that gets replaced with a real value from inventory at runtime |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:42 AM EST.*
