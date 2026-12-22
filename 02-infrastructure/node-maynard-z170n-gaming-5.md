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

The board has 4 [DIMM](#learning-corner-acronyms-tlas--key-concepts) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability—all resolved at render time so the profile stays portable across environments.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly, confirming no configuration drift. The `code-scout` role is listed under `future` and is excluded from drift calculations per the `state_semantics` block in `profile_infra.yaml`.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |

Detected state confirms `llama-server` is **running** on port `8080`, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the machine. This is the healthy state the homelab's reconciliation loop aims for.

## Deployment & Wiring

### Endpoint Configuration

The node's endpoint is resolved from `inventory.json` via three templated fields:

- **address** — `192.168.1.103` (from `${INVENTORY.maynard-Z170N-Gaming-5.ip}`)
- **ssh_port** — templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **fqdn** — templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Wiring

`llama-server` listens on port **8080** and is managed as a systemd unit (unit name templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is actively running and serving the `qwen2.5-coder-7b` GGUF model.

### Hardware Declaration

The hardware specs in `profile_infra.yaml` are partially static (CPU, GPU, architecture) and partially templated:

- `memory_gb`, `os`, `init`, and `docker` are pulled from inventory at render time
- `model`, `arch`, `cpu`, and `accelerator` are hardcoded in the profile

This split allows the profile to remain readable while still adapting to inventory changes for volatile properties.

### Node YAML File

A dedicated node YAML (`homelab-iac/hardware/maynard-z170n-gaming-5.yaml`) captures low-level hardware discovery data including full memory slot details, BIOS version, and board vendor information. This file serves as the ground-truth hardware snapshot feeding into the broader infrastructure profile.

### Position in the Homelab

Within the cluster, `maynard-Z170N-Gaming-5` operates as the fast, lightweight inference tier. It complements `agx-orin` (the tier-2-deep-strategist running larger models like Qwen4-35B) by handling quick code-generation tasks where latency matters more than model depth. Both nodes expose `llama-server` on port 8080, making them interchangeable from a client perspective while serving different model tiers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical form factor of RAM sticks that plug into a motherboard. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs each second. |
| **BIOS** | Basic Input/Output System — low-level firmware that initializes hardware before the OS boots. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) used to identify a machine on the network. |
| **GGUF** | A binary file format for storing quantized language models, used by llama.cpp and llama-server. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference on smaller models. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **Systemd unit** | A service definition file managed by systemd (Linux init system) that controls how a program starts, stops, and restarts. |
| **Inventory.json** | The central source-of-truth file in `~/homelab-iac/` that stores per-node runtime values (IP, ports, OS) referenced by templates. |
| **Profile_infra.yaml** | The declarative infrastructure profile that defines all nodes, their roles, services, and expected state for the homelab. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:26 AM EST.*
