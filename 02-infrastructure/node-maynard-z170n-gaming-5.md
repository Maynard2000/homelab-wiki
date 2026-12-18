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

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model is recorded in `status.loaded_models` as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

The node reports zero drift. Operator intent and machine-observed reality are identical across all tracked dimensions: registration, roles, service state, and loaded models.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved through inventory templates:

- **Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH Port**: `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (state: `enabled`, meaning it starts on boot). The unit name itself is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, DIMM slot population, and memory part numbers—providing a hardware ground truth separate from the service-oriented `profile_infra.yaml`.

### Registration

The node is marked `registered: true`, confirming it is an active, managed member of the homelab fleet. It is inventoried in `~/homelab-iac/inventory.json` and referenced by the IaC repository at `~/homelab-iac`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, using schema version **1.0**.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `host.lan`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — low-level firmware that boots the machine |
| **GPU** | Graphics Processing Unit — a parallel processor used here for AI inference acceleration |
| **LLM** | Large Language Model — an AI model that generates and completes text/code |
| **systemd** | The default init system and service manager on most Linux distributions |
| **Drift** | The difference between what you declared (intent) and what the machine actually reports (reality) |
| **Tier-1-fast-tactician** | Homelab role label: a fast, low-latency inference node for quick tasks |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization |
| **Code-scout** | Planned future role for automated code review and scouting workflows |
| **Schema version** | A version tag on the config format ensuring parsers and tools stay compatible |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:19 PM EST.*
