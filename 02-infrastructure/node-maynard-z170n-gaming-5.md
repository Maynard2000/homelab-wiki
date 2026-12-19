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
| Unit | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model is recorded in the status block as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's state semantics.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

Zero drift indicates the node's observed state matches its declared intent exactly. This is the cleanest status in the homelab—compare with `agx-orin`, which currently shows drift (defined active, detected unreachable).

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes (`0420` = G.Skill), part numbers, and configured speeds. It serves as the ground-truth hardware reference separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY...ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY...ssh_port}` |
| FQDN | `${INVENTORY...fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`. The node is reachable on the local network at `192.168.1.103`.

### Service Management

The `llama-server` service is managed as a systemd unit (the init system is templated via `${INVENTORY...init}`). The unit name itself is also templated, allowing flexibility if the unit file is renamed or reorganized. The service is set to `enabled` state, meaning it starts automatically on boot.

### IaC Repository Structure

The node's configuration spans two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Physical hardware inventory |
| `inventory.json` | Runtime variable resolution |

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last discovery pass refreshed detected state.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node has headroom to double or quadruple its current 16 GB RAM. The GTX 1080 Ti provides 11 GB of VRAM, which comfortably fits the current 7B-parameter model. The `code-scout` future role may require additional model loading or orchestration changes, but no additional services are currently defined under `future` for this node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **VRAM** | Video RAM — memory on a GPU, used for model weights and inference buffers |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used here |
| **MT/s** | Mega Transfers per second — memory speed rating |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization |
| **Code-scout** | Planned future role for automated code review or analysis |
| **Systemd unit** | A service managed by the Linux systemd init system |
| **Schema version** | Version tag on the IaC config format, ensuring compatibility |
| **RAG** | Retrieval-Augmented Generation — combining search with LLM responses |
| **7B** | 7 billion parameters — the size of the `qwen2.5-coder` model |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:45 AM EST.*
