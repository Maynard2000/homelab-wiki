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

Defined and detected roles are in perfect alignment—no role drift exists. The **code-scout** role is listed under `future`, meaning it is planned work excluded from drift calculations.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | none |

Zero drift indicates the node's observed state matches its declared intent exactly. This is the ideal state for a production homelab node.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and memory speed negotiation details. It serves as the ground truth for physical hardware auditing separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`. The only hardcoded port visible in detection data is **8080** for the llama-server service.

### Systemd Integration

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. Based on the pattern used by other nodes in the cluster (e.g., `llama-server.service` on `agx-orin`), this node likely runs a `llama-server.service` systemd unit. The `state: enabled` declaration ensures the unit starts automatically at boot via systemd.

### IaC Repository Structure

The node's configuration spans two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Physical hardware specs |

The `inventory.json` file provides all templated values. The `profile_infra.yaml` schema version is `1.0`, with the latest inventory snapshot dated `2026-12-03T13:50:21Z`.

### Registration

The node is marked `registered: true`, meaning it is actively tracked by the homelab's discovery and drift-detection tooling. It is not a dormant or decommissioned entry.

### Comparison with Cluster Peers

Unlike `agx-orin` (which shows drift: present, is unreachable, and runs a larger 35B model), `maynard-Z170N-Gaming-5` is fully operational with no drift. It serves a smaller but specialized 7B coder model, fitting its tier-1-fast-tactician role of low-latency code completion rather than deep strategic reasoning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current standard RAM type |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Role designation for a node optimized for fast, low-latency inference |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **Unit** | A systemd unit file that defines how a service starts, stops, and restarts |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **qwen2.5-coder-7b** | A 7-billion parameter language model fine-tuned for code tasks by Alibaba's Qwen team |
| **

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:35 AM EST.*
