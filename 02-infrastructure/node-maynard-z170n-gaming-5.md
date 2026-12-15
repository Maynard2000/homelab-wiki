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
| State | enabled |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The **code-scout** role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports `drift: none`. Both the defined state and detected state are `active`, and the loaded model on port 8080 matches expectations (`qwen2.5-coder-7b`). This is a healthy, fully-converged node.

### Hardware Detail File

A dedicated hardware YAML lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware-level inventory complement to the service-level declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Field | Value |
|-------|-------|
| Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`, keeping the YAML portable across environments.

### Systemd Unit

The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled`, ensuring automatic startup on boot. The init system for this node is declared in the inventory and referenced in the hardware specs block.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

- **Source of truth:** `profile_infra.yaml` (schema version 1.0)
- **Inventory source:** `~/homelab-iac/inventory.json`
- **IaC repo:** `~/homelab-iac`
- **Last snapshot:** 2026-12-03T13:50:21Z

The node is `registered: true`, meaning discovery agents can reach it and report back detected state. This enables automated drift detection—comparing operator-defined intent against machine-observed reality.

### Comparison with Homelab Peers

Unlike `agx-orin` (which currently shows drift and is unreachable), `maynard-Z170N-Gaming-5` is fully operational. It serves a smaller but faster model (`qwen2.5-coder-7b` vs. `Qwen4-35B-A3B` on the AGX Orin), fitting its tier-1-fast-tactician role of low-latency code assistance rather than deep strategic reasoning.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, memory can be doubled to 32 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1. This would support larger models or additional concurrent workloads. The planned **code-scout** role may drive this expansion.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Systemd** | Linux init system and service manager; handles starting/stopping services |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM layer |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review/scouting tasks |
| **Schema version** | Structural version of the YAML format, ensuring parsers handle fields correctly |
| **Inventory** | A JSON file storing per-node runtime values (IP, RAM, OS) referenced by templates |
| **GPU** | Graphics Processing Unit — used here for accelerated model inference |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:16 PM EST.*
