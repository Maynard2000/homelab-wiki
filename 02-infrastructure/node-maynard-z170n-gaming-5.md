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

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. Detection confirms `llama-server` is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully converged: operator intent matches machine-observed reality across all dimensions—status, roles, and services.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details (manufacturer ID `0420`, part numbers, configured speeds)—that complement the higher-level service and role declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint values are resolved from `~/homelab-iac/inventory.json` at provisioning time. The node is reachable on the local network at `192.168.1.103`.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to **enabled**, meaning it starts automatically on boot. The detected state confirms it is currently **running** and serving the `qwen2.5-coder-7b` model on port 8080.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json              # Source of truth for templated values
├── profile_infra.yaml          # Node roles, services, drift status
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Low-level hardware specs
```

The inventory snapshot date is **2026-12-03T13:50:21Z**. The `iac_repo` path is `~/homelab-iac`, and the schema version is `1.0`.

### Registration

The node is marked `registered: true` in `profile_infra.yaml`, confirming it is an active, managed member of the homelab fleet. It is discovered by the infrastructure tooling and its state is continuously reconciled against the defined intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `maynard.homelab.local`) |
| **DDR4** | Double Data Rate 4 — the generation of RAM standard used on this motherboard |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; higher is faster |
| **DIMM** | Dual Inline Memory Module — a physical RAM stick that plugs into the motherboard |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware before the OS boots |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop CPUs |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **Drift** | The gap between what you declared (intent) and what the machine is actually doing (reality); zero drift = perfect alignment |
| **Tier-1-fast-tactician** | A role designation meaning this node handles quick, latency-sensitive inference tasks |
| **Bare-metal inference** | Running AI models directly on physical hardware rather than inside a VM or container |
| **Code-scout** | A planned future role for automated code review or code-quality scouting |
| **Inventory** | A JSON file (`inventory.json`) that stores per-node facts (IP, RAM, OS) referenced by templates in YAML configs |
|

---
*Curated by Raphael from Git + RAG on 2026-12-16 10:55 AM EST.*
