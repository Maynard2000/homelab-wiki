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

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

This node is in a clean state: operator intent matches machine-observed reality across all dimensions—roles, services, and status.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, capturing low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and configured speeds. This file serves as the ground-truth hardware reference for the node.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (state: `enabled`, meaning it starts on boot). The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the inventory to define the exact systemd unit file path without hardcoding it in the profile.

### IaC Repo Structure

```
~/homelab-iac/
├── inventory.json                          # Source of truth for templated values
├── profile_infra.yaml                     # Node declarations, roles, services
└── hardware/
    └── maynard-z170n-gaming-5.yaml        # Low-level hardware specs
```

The `profile_infra.yaml` file uses a `schema_version: '1.0'` and records an `inventory_snapshot` timestamp. The templating system (`${INVENTORY.*}`) decouples static infrastructure intent from dynamic per-node values, enabling a single profile to describe multiple nodes consistently.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, confirming it is an active, managed member of the homelab fleet. It is discovered by the system and its state is refreshed automatically during discovery cycles.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The default init system and service manager on most Linux distributions |
| **drift** | The difference between defined (intended) state and detected (actual) state |
| **tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **code-scout** | Planned role for automated code review/scouting tasks |
| **llama-server** | A lightweight HTTP server for running LLMs locally (part of the llama.cpp ecosystem) |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family |
| **GPU** | Graphics Processing Unit — used here for accelerated model inference |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD CPUs |
| **templating** | Using `${VARIABLE}` placeholders resolved at runtime from a data source |
| **inventory.json** | The central data file holding per-node runtime values (IP, RAM, OS, etc.) |

---
*Curated by Raphael from Git + RAG on 2026-12-16 12:18 AM EST.*
