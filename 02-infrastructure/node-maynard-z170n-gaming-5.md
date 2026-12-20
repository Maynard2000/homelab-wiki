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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

Zero drift means the operator's declared intent matches the machine-observed reality exactly. No remediation is needed.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` via SSH on a port defined in `inventory.json`. The FQDN is also templated from inventory, keeping DNS and addressing consistent across the IaC stack.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is pulled from inventory at `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the same playbook logic to work across nodes with different unit naming conventions.

### Hardware Detail File

A dedicated hardware YAML lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, memory speeds—that are not templated in `profile_infra.yaml` but are useful for hardware audits and capacity planning.

### Inventory Source

All templated values resolve from `~/homelab-iac/inventory.json`. The inventory snapshot date is **2026-12-03T13:50:21Z**. To update any value (IP, port, unit name, RAM), modify the inventory file and re-run the relevant Ansible playbooks or discovery passes.

### Loaded Models

Currently one model is loaded and serving:

- **Port 8080** → `qwen2.5-coder-7b`

No additional models are loaded. Future model additions would appear under `status.loaded_models` after discovery refresh.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.homelab.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick plugged into the motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the current standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — memory speed metric; higher is faster |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware before the OS boots |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **drift** | The difference between what you declared (intent) and what the machine is actually doing (reality) |
| **tier-1-fast-tactician** | Homelab role label: a fast, low-latency inference node for quick tasks like code completion |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization |
| **code-scout** | Planned future role for automated code review and scouting workflows |
| **llama-server** | A lightweight HTTP server for running LLMs locally, part of the llama.cpp ecosystem |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model from Alibaba's Qwen family, fine-tuned for code tasks |
| **Ansible** | The automation engine used to deploy and configure homelab nodes from YAML playbooks |
| **inventory.json** | The central JSON file holding per-node facts (IP, RAM, ports) that templated YAML files reference |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:37 PM EST.*
