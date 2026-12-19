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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This means the operator's declared intent (`profile_infra.yaml`) is fully satisfied by the machine's observed reality. No remediation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It serves as the ground truth for physical inventory and feeds into the templated inventory references used by `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The unit is set to `enabled`, ensuring it starts automatically at boot without manual intervention.

The model served is `qwen2.5-coder-7b`, a 7-billion parameter code-focused language model. This aligns with the node's tier-1-fast-tactician role—prioritizing speed and code-specific intelligence over breadth.

### Registration & Discovery

The node is marked `registered: true` in `profile_infra.yaml`, meaning it participates in automated discovery and drift detection. The discovery process compares:

1. **Defined state** — what the operator declared in YAML
2. **Detected state** — what the machine actually reports at probe time

When these diverge, drift is flagged. Currently, both states are `active` with matching roles and services, so no alerts fire.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All templated values resolve against this snapshot stored in `~/homelab-iac/inventory.json`.

### Expansion Path

With two empty DIMM slots available (up to 64 GB total), the node has headroom for additional memory. This could support larger models or multiple concurrent model loads if the future `code-scout` role demands it. The GTX 1080 Ti provides 11 GB of VRAM, which comfortably fits the current 7B model but would constrain larger deployments.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs per second (often loosely called "MHz"). |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this host (e.g., `maynard.local`). |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Role designation meaning this node handles quick, latency-sensitive inference tasks—first responder for code generation. |
| **Bare-metal inference** | Running model inference directly on physical hardware without containerization or VM abstraction. |
| **Code-scout** | Planned future role for automated code review or scouting workflows. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how services start, stop, and restart. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative YAML/JSON files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLM output with retrieved knowledge base content. |
| **LLM** | Large Language Model — the AI model class served by `llama-server` on this node. |
| **qwen2.

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:36 AM EST.*
