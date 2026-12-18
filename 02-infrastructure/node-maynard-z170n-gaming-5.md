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
| Unit file | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit reference in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The `future` services list is empty—no additional services are planned.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The **code-scout** role is aspirational and excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed state matches operator intent exactly. No remediation is required.

## Deployment & Wiring

### Network Endpoints

| Endpoint | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API | port 8080 (llama-server) |

All endpoint values resolve from `~/homelab-iac/inventory.json` at playbook execution time. The node is registered (`registered: true`), meaning it participates in automated discovery and drift detection.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is defined via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit file name is templated in `profile_infra.yaml` and resolves from inventory. The service is set to `enabled` state, ensuring it starts on boot.

### Hardware Detail File

A dedicated hardware spec file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level hardware facts—board vendor, BIOS version, DIMM slot population, memory part numbers—and serves as the source of truth for hardware inventory and capacity planning.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json              # Runtime variable source
├── profile_infra.yaml          # Node role & service definitions
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Hardware specs
```

The `profile_infra.yaml` file uses `schema_version: '1.0'` and references an inventory snapshot dated `2026-12-03T13:50:21Z`. All templated values are resolved at playbook run time from `inventory.json`, keeping hardware-specific details out of the profile definition itself.

### GPU Considerations

The NVIDIA GeForce GTX 1080 Ti provides the acceleration for `qwen2.5-coder-7b` inference. With 16 GB system RAM and the 1080 Ti's VRAM, this node is sized for 7B-parameter models. Larger models (such as the 35B-class models running on `agx-orin`) are not feasible on this hardware.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain address of a host (e.g., `maynard.local`) |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup |
| **LLM** | Large Language Model—AI model that generates text, code, or completions |
| **MT/s** | Mega Transfers per second—memory speed metric; higher = faster data throughput |
| **RAM** | Random Access Memory—volatile working memory for running processes |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine |
| **VRAM** | Video RAM—dedicated memory on a GPU, used for model weights and inference buffers |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before OS boot |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that slots into a motherboard |
| **Drift** | Mismatch between defined intent (what you declared) and detected reality (what's actually running) |
| **Tier-1-fast-tactician** | Homelab role label: a low-latency, quick-response inference node for time-sensitive tasks |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization |
| **Code-scout** | Planned future role: automated code review or code-quality scouting workflows |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **Schema version** | A version tag on config files ensuring parsers handle the

---
*Curated by Raphael from Git + RAG on 2026-12-17 07:45 PM EST.*
