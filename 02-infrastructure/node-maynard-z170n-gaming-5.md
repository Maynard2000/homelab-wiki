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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift. The `code-scout` role is listed under `future`, meaning it is planned work excluded from drift calculations.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Status (future) | active |
| Drift | **none** |

Zero drift indicates the node's observed state matches operator intent exactly. This is the ideal state for a production homelab node.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth hardware inventory separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Service

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). With `state: enabled`, the unit is configured to start automatically at boot. The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`.

### Inference Endpoint

The node exposes a single HTTP endpoint:

- **Port 8080** — `llama-server` serving `qwen2.5-coder-7b`

This follows the same port convention used across the homelab (e.g., `agx-orin` also runs `llama-server` on 8080), enabling consistent client configuration across inference nodes.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, confirming it is tracked by the homelab's discovery and drift-detection pipeline. The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) reflects the last full discovery pass.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

Unlike `agx-orin` (which shows drift and is currently unreachable), `maynard-Z170N-Gaming-5` is fully operational with no configuration gaps.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **DDR4** | Double Data Rate 4 SDRAM — the current-generation (at time of writing) standard for system memory modules. |
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM that plugs into a motherboard slot. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; higher is faster. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed here for AI inference. |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware before the OS boots. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages daemons, boot-time startup, and logging. |
| **Drift** | The difference between *defined* intent (what the operator declared) and *detected* reality (what the machine actually reports). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference—typically smaller models served quickly. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-s

---
*Curated by Raphael from Git + RAG on 2026-12-19 08:35 PM EST.*
