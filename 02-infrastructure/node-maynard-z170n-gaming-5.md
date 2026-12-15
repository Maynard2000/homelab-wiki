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
| State | enabled |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | `tier-1-fast-tactician`, `bare-metal-inference` |
| Detected | `tier-1-fast-tactician`, `bare-metal-inference` |
| Future | `code-scout` |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches operator intent exactly. This is the target state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—providing a hardware ground truth separate from the service-level declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `inventory.json` → `.ip` |
| SSH port | `inventory.json` → `.ssh_port` |
| FQDN | `inventory.json` → `.fqdn` |
| LLM port | 8080 (detected) |

All endpoint values are templated from `~/homelab-iac/inventory.json`, keeping secrets and environment-specific values out of the profile YAML.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the same profile structure to work across nodes with different unit naming conventions.

The service is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### IaC Repository Structure

```
~/homelab-iac/
├── inventory.json          # Secrets, IPs, env-specific values
├── profile_infra.yaml      # Node declarations & service intent
└── hardware/
    └── maynard-z170n-gaming-5.yaml  # Hardware ground truth
```

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last discovery pass refreshed detected state.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only node in the homelab with zero drift, making it the most reliable inference endpoint. The `agx-orin` node, by contrast, is currently unreachable with drift present.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative YAML/JSON files instead of manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `host.lan`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric (often loosely called MHz) |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before OS boot |
| **systemd** | The default init system and service manager on most Linux distributions |
| **drift** | The difference between *defined* intent (what you declared) and *detected* reality (what the machine actually is) |
| **tier-1-fast-tactician** | Homelab role label: a fast, low-latency inference node for quick tasks like code completion |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization |
| **code-scout** | Planned future role: automated code review or scouting workflows |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models locally |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from Alibaba's Qwen family |
| **GGUF** | A model file format optimized for CPU/GPU inference with llama.cpp |
| **schema_version** | A version tag on the profile YAML ensuring tooling parses it correctly |
| **inventory.json

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:21 AM EST.*
