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
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port from inventory, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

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
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the operator's declared intent matches machine-observed reality exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node's endpoint is resolved through inventory templates:

- **Address:** `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103`
- **SSH port:** `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`
- **Service port:** 8080 (llama-server)

### Systemd Service

The `llama-server` runs as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The unit file name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), allowing the IaC repo to remain portable across environments. The init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`.

### Infrastructure-as-Code Pipeline

1. **Inventory source:** `~/homelab-iac/inventory.json` holds the raw facts (IP, RAM, OS, ports, unit names).
2. **Profile declaration:** `profile_infra.yaml` references inventory via `${INVENTORY.*}` templates, defining roles, services, and hardware specs.
3. **Hardware detail:** `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores low-level hardware discovery data (DIMM slots, BIOS version, board vendor).
4. **Discovery loop:** A discovery process refreshes the `detected` fields. The `defined` fields remain operator-authored and authoritative. Drift is computed by comparing the two.

### Registration

The node is marked `registered: true`, confirming it is an active, managed member of the homelab fleet. It is reachable and responsive to discovery probes.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node can be upgraded to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1 with matching DDR4 modules. This would enable serving larger models or running additional inference workloads alongside `qwen2.5-coder-7b`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|------|---------|
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **LLM** | Large Language Model — an AI model trained on text to generate and complete language |
| **MT/s** | Mega Transfers per second — memory speed metric; higher = faster data throughput |
| **RAM** | Random Access Memory — volatile working memory; more RAM allows larger models |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **systemd** | The init system and service manager on most modern Linux distributions; controls what starts at boot |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like "RAM" or "GPU" |
| **Drift** | The difference between what you *declared* a system should be (defined) and what it *actually* is (detected). Zero drift = perfect alignment |
| **Defined vs. Detected** | Defined = operator-authored intent (authoritative). Detected = machine-observed reality (read-only, refreshed by discovery). Future = planned work, excluded from drift calculations |
| **tier-1-fast-tactician** | Homelab role label for a node optimized for fast, low-latency inference — the "quick responder" |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or cloud abstraction |
| **code-scout** | Planned future role for automated code review or code-quality scouting workflows |
| **DIMM** | Dual In-line Memory Module — the physical RAM stick that slots into a motherboard |
| **x86_6

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:01 PM EST.*
