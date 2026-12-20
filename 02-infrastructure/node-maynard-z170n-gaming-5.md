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
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

This node is fully converged. The operator's intent matches observed reality across all dimensions: registration, roles, service state, and loaded models.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, following the same convention used across the homelab (e.g., `agx-orin` also serves llama-server on 8080).

### Systemd Service

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. Based on the homelab convention (visible in `agx-orin`'s definition), this resolves to `llama-server.service`. The unit is set to `enabled`, ensuring it starts automatically on boot via systemd.

### Infrastructure-as-Code Integration

The node's hardware details are captured in a dedicated file at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file stores low-level system facts (DMI data, memory slot details, BIOS version) that feed into the higher-level `profile_infra.yaml` declaration. The separation keeps hardware discovery artifacts distinct from operator-authored intent.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot stored in `~/homelab-iac/inventory.json`.

### Comparison with Homelab Peers

| Node | Role | GPU | Model |
|------|------|-----|-------|
| maynard-Z170N-Gaming-5 | tier-1-fast-tactician | GTX 1080 Ti | qwen2.5-coder-7b |
| agx-orin | tier-2-deep-strategist | Orin (nvgpu) | Qwen4-35B-A3B |

The maynard node handles fast, lightweight code tasks while the AGX Orin serves as the heavier reasoning engine. This tiered approach keeps latency low for interactive coding workflows.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel compute, used here for AI inference |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **LLM** | Large Language Model — an AI model trained on text to generate and complete code or prose |
| **MT/s** | Mega Transfers per second — memory speed metric; higher = faster data throughput |
| **RAG** | Retrieval-Augmented Generation — a technique combining search with LLM generation |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **TLA** | Three-Letter Acronym — shorthand formed from initial letters of a phrase |
| **tier-1-fast-tactician** | Homelab role: a low-latency node for quick, lightweight inference tasks |
| **tier-2-deep-strategist** | Homelab role: a heavier node for complex reasoning and deep analysis |
| **bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **code-scout** | Planned future role for automated code review and scouting workflows |
| **drift** | Discrepancy between defined intent and detected reality on a node |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DMI** | Desktop Management Interface — standardized data about hardware (vendor, board, BIOS) |
| **GTX 1080 Ti** | NVIDIA's Pascal-architecture GPU with 11 GB VRAM,

---
*Curated by Raphael from Git + RAG on 2026-12-20 09:04 AM EST.*
