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
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no role drift. The `code-scout` role is future-only and excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches operator intent exactly. This is the target state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—discovered via hardware probing. It complements the higher-level service and role declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

The node's network identity is resolved through inventory templates:

- **IP Address:** `192.168.1.103`
- **SSH Port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Wiring

`llama-server` listens on port **8080** and is managed as a systemd unit (the `init` field is templated from inventory, confirming systemd as the init system). The unit is set to `enabled`, ensuring the inference service starts automatically on boot without manual intervention.

### Inventory Integration

All node-specific values flow from `~/homelab-iac/inventory.json` through template variables. This single-source-of-truth pattern means:

1. Changing the node's IP, SSH port, or service port requires updating only `inventory.json`.
2. `profile_infra.yaml` picks up changes automatically via `${INVENTORY.*}` references.
3. The hardware YAML file provides independent, probe-derived facts that don't depend on templates.

### Registration State

The node is `registered: true`, meaning it is actively tracked in the homelab inventory and subject to discovery and drift detection. The inventory snapshot date is `2026-12-03T13:50:21Z`.

### Comparison with Homelab Peers

Unlike `agx-orin` (which shows drift—defined as active but detected as unreachable), `maynard-Z170N-Gaming-5` is fully operational with no discrepancies. The GTX 1080 Ti provides dedicated GPU acceleration for inference, while the i7-6700K handles orchestration overhead.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format used for configuration files |
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks |
| **DDR4** | Double Data Rate 4 SDRAM—the generation of RAM technology used on this board |
| **MT/s** | Mega Transfers per second—measures memory data transfer rate |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel workloads like ML inference |
| **x86_64** | 64-bit instruction set architecture used by Intel and AMD desktop CPUs |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **Drift** | The difference between defined (intended) state and detected (actual) state of a node |
| **IaC** | Infrastructure as Code—managing infrastructure through machine-readable definition files |
| **LLM** | Large Language Model—AI models capable of generating and completing text/code |
| **TLA** | Three-Letter Acronym—an abbreviation formed from initial letters of a phrase |
| **tier-1-fast-tactician** | A homelab role designation for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization or virtualization |
| **code-scout** | A planned future role for automated code review and scouting workflows |
| **qwen2.5-coder-7b** | A 7-billion parameter language model from the Qwen family, specialized for code tasks |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:38 PM EST.*
