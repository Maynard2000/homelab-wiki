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

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 serving the `qwen2.5-coder-7b` model. The `future` services list is empty—no additional services are planned.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly, confirming no role drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics defined in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |

This node is fully converged—operator intent matches observed reality with no discrepancies.

## Deployment & Wiring

### Network & Access

The node is reachable at `192.168.1.103` on the homelab LAN. SSH access is configured via the templated `ssh_port` from inventory. The `llama-server` API is exposed on port **8080**, making it available to other homelab services for inference requests.

### Systemd Service

The `llama-server` runs as a systemd unit (state: enabled), meaning it starts automatically on boot. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` in the infrastructure profile, allowing flexible unit naming without hardcoding.

### Infrastructure as Code

The node's hardware details are captured in a dedicated hardware file at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which records:

- System vendor and board identification
- BIOS version and date
- Full memory slot topology (populated and empty)
- DIMM manufacturer, part numbers, and speeds

This hardware YAML feeds into the broader `profile_infra.yaml` declaration, maintaining a clean separation between raw hardware discovery and operator-defined service intent.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, with the IaC repository located at `~/homelab-iac`. All templated values resolve from `~/homelab-iac/inventory.json` at deployment time.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for memory upgrades. The GTX 1080 Ti (11 GB VRAM) comfortably fits the current 7B parameter model. Future `code-scout` role activation may require additional services or model changes but no new hardware is currently planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the RAM standard used here |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **VRAM** | Video RAM — memory on a GPU |
| **FQDN** | Fully Qualified Domain Name — complete hostname with domain suffix |
| **LLM** | Large Language Model — AI model for text generation |
| **Drift** | Discrepancy between defined intent and detected reality in a system |
| **Systemd** | Linux init system and service manager |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
| **Schema version** | Version tag on the infrastructure profile format (currently 1.0) |
| **State semantics** | Rules defining how `defined`, `detected`, and `future` states interact for drift calculation |

---
*Curated by Raphael from Git + RAG on 2026-12-17 08:29 AM EST.*
