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
| Model served | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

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

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` via SSH on a port defined in inventory. The FQDN is also templated from `inventory.json`. All endpoint details resolve through the `${INVENTORY.maynard-Z170N-Gaming-5.*}` variable pattern.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, ensuring it starts automatically on boot.

### Hardware Data Source

Detailed hardware specs (memory slots, BIOS version, board vendor) are captured in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file is the authoritative source for physical hardware discovery data and feeds into the infrastructure profile.

### IaC Repository Structure

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Node roles, services, drift status |
| `inventory.json` | Endpoint, RAM, OS, Docker details |
| `hardware/maynard-z170n-gaming-5.yaml` | Physical hardware specs |

The inventory snapshot date is `2026-12-03T13:50:21Z`, captured at the time of the most recent discovery run.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DDR4** | Double Data Rate 4 — the current-generation RAM standard used on this board |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **DIMM** | Dual Inline Memory Module — a physical RAM stick |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before OS boot |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | The difference between what you declared (intent) and what the machine actually reports (reality) |
| **tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **code-scout** | Planned future role for automated code review and scouting tasks |
| **llama-server** | The inference server binary that serves GGUF-format language models via an API |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family |
| **GGUF** | A model file format optimized for llama.cpp-based inference |
| **x86_64** | The 64-bit CPU architecture used by Intel and AMD desktop processors |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:05 PM EST.*
