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

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. The detected state confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

Zero drift indicates the node's observed state matches operator intent exactly. No remediation is required.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. It captures low-level system facts: vendor strings, BIOS version/date, per-slot memory details (manufacturer code `0420`, part number `F4-3200C16-8GTZ`, configured speed), and board identification. This file serves as the ground truth for hardware discovery and inventory reconciliation.

## Deployment & Wiring

### Network & Access

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are resolved from the inventory file. The `llama-server` API is exposed on port 8080 for inference requests.

### Systemd Integration

The `llama-server` service is managed as a systemd unit (the node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts automatically on boot. The unit name itself is templated in `profile_infra.yaml`, allowing flexible naming across the fleet while maintaining a single source of truth.

### IaC Repository Structure

The node's configuration lives across two key files in `~/homelab-iac`:

- **`profile_infra.yaml`** — Declares the node's endpoint, hardware specs, roles, services, and drift status. Uses `${INVENTORY.*}` templating for environment-specific values.
- **`hardware/maynard-z170n-gaming-5.yaml`** — Stores raw hardware discovery data (memory slots, BIOS, board vendor). Used for inventory reconciliation and hardware-aware automation.

### Inventory Source

All templated values resolve from `~/homelab-iac/inventory.json` (snapshot date: 2026-12-03T13:50:21Z). This JSON file is the single source of truth for node-specific runtime values including IP, SSH port, RAM, OS, init system, Docker availability, and service port/unit mappings.

### Model Serving

The node currently serves `qwen2.5-coder-7b` via `llama-server` on port 8080. This is a 7-billion parameter code-focused model running on the GTX 1080 Ti's GPU. The model is loaded and confirmed in the detected state, matching the defined intent with no discrepancies.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed rating |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | The difference between declared intent (defined) and observed reality (detected) |
| **bare-metal** | Running directly on physical hardware without a hypervisor or VM |
| **LLM** | Large Language Model — AI model capable of text generation and code completion |
| **GPU** | Graphics Processing Unit — specialized processor used here for AI acceleration |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD CPUs |
| **YAML** | Yet Another Markup Language — human-readable config file format |
| **JSON** | JavaScript Object Notation —

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:26 AM EST.*
