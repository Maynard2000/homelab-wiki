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

The service is defined once in `profile_infra.yaml` with templated port and unit references. Discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded—matching defined intent exactly.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Both defined and detected roles match perfectly. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Dimension | Status |
|-----------|--------|
| Defined | active |
| Detected | active |
| Drift | **none** |

This node is fully converged—no configuration drift exists between the operator's declared intent and the machine's observed state.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at playbook execution time from `inventory.json`, keeping the profile declarative and environment-agnostic.

### Systemd Unit

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is declared with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running`.

### Hardware Detail File

A dedicated hardware YAML lives at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a hardware inventory record separate from the service-level profile.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot, ensuring reproducibility across Ansible runs and drift detection cycles.

### Integration with Homelab IaC

The node participates in the broader `homelab-iac` repository structure:

- **`profile_infra.yaml`** — declares roles, services, and drift status
- **`hardware/maynard-z170n-gaming-5.yaml`** — stores hardware discovery data
- **`inventory.json`** — provides runtime variable resolution

This separation keeps hardware facts, service intent, and environment-specific values in distinct layers, enabling clean audits and automated drift detection.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | Divergence between declared configuration (intent) and actual system state |
| **bare-metal** | Running directly on physical hardware, not inside a VM or container |
| **LLM** | Large Language Model — AI model capable of text generation and code completion |
| **GPU** | Graphics Processing Unit — parallel processor used here for AI inference acceleration |
| **Ansible** | Automation tool that executes YAML playbooks to configure systems |
| **YAML** | Yet Another Markup Language — human-readable config file format |
| **tier-1-fast-tactician** | Homelab role label: low-latency, quick-response inference node |
| **code-scout** | Planned role: automated code review/scanning agent |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD desktop CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:32 PM EST.*
