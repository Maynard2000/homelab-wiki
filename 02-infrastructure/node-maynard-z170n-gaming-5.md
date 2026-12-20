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

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

Zero drift means the operator's declared intent matches machine-observed reality exactly. This node is fully compliant with its infrastructure-as-code definition.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers, and configured speeds. It serves as the ground truth for hardware discovery and is separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM Port | 8080 |

All endpoint values are resolved at deploy time from `inventory.json`. The LLM service listens on port 8080, consistent with the homelab-wide convention for `llama-server` instances (the `agx-orin` node also uses 8080 for its LLM service).

### Systemd Unit

The `llama-server` service runs as a systemd unit. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, resolved from inventory at provisioning time. The init system for this node is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`, confirming systemd as the service manager.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, meaning it is tracked by the homelab's discovery pipeline. Discovery refreshes the `detected` fields—roles, services, status, and loaded models—providing continuous drift detection against the operator's `defined` intent.

### IaC Repository Structure

The node's configuration spans two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware specs, memory, BIOS |

The `inventory.json` file provides all templated values. The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last snapshot was taken.

### Comparison with Homelab Peers

This node is one of several compute nodes in the homelab. Unlike `agx-orin` (aarch64, Jetson AGX Orin, currently unreachable with drift present), `maynard-Z170N-Gaming-5` is fully operational with zero drift. The `orin-nano` node is also registered. The maynard node's x86_64 architecture and GTX 1080 Ti GPU make it the go-to for fast, code-focused inference tasks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used on this board |
| **MT/s** | Mega Transfers per second — memory speed metric; higher is faster |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots |
| **Drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`) |
| **LLM** | Large Language Model — AI model that generates text, code, or completions |
| **GPU** | Graphics Processing Unit — hardware accelerator used for fast model inference |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **YAML** | Yet Another Markup Language — human-readable config file format |
| **Tier-1-fast-tactician** | Homelab role label: a node optimized for quick, low-latency responses |
| **B

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:02 AM EST.*
