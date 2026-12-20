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
| Loaded model | `qwen2.5-coder-7b` |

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
| Drift | **none** |

This node is fully converged. The operator's intent matches machine-observed reality across all dimensions: registration, roles, service state, and loaded models.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details including manufacturer codes and part numbers. It serves as the ground truth for hardware discovery and capacity planning.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and the FQDN are resolved from the inventory file. The `llama-server` API is exposed on port 8080 for inference requests.

### Systemd Unit

The service unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). Based on the pattern used across the homelab (e.g., `llama-server.service` on `agx-orin`), this resolves to `llama-server.service`. The unit is set to `enabled` state, ensuring it starts automatically on boot via systemd.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

- **Inventory source**: `~/homelab-iac/inventory.json` provides runtime values (IP, RAM, OS, ports)
- **Profile definition**: `profile_infra.yaml` declares intent—roles, services, expected state
- **Hardware specs**: `homelab-iac/hardware/maynard-z170n-gaming-5.yaml` stores discovered hardware facts
- **Drift detection**: The system compares `defined` vs `detected` states; `future` items are excluded

The inventory snapshot date is `2026-12-03T13:50:21Z`, indicating the last full discovery pass.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

Unlike `agx-orin` (which shows drift—defined active but detected unreachable), `maynard-Z170N-Gaming-5` is fully operational with no intervention required.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname (e.g., `host.domain.tld`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The default init system and service manager on most Linux distributions |
| **drift** | Mismatch between declared intent (`defined`) and observed reality (`detected`) |
| **tier-1-fast-tactician** | Homelab role: low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization |
| **code-scout** | Planned role for automated code review/scouting (future, not yet active)

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:53 PM EST.*
