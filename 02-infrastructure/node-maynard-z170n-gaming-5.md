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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start automatically on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The **code-scout** role is listed as future work and is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed state matches the operator-authored intent exactly. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML lives at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth hardware inventory separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

The node is reachable at `192.168.1.103` on the SSH port and FQDN defined in `inventory.json`. The `llama-server` API is exposed on port **8080**, making it accessible to other homelab nodes for inference requests.

### Service Management

The `llama-server` service runs as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). With `state: enabled` in the profile, the service is configured to start on boot via systemd. The init system for this node is recorded in `inventory.json` under the `init` key.

### Infrastructure-as-Code Flow

1. **Inventory** (`~/homelab-iac/inventory.json`) stores raw node facts: IP, SSH port, FQDN, RAM, OS, Docker status.
2. **Hardware YAML** (`homelab-iac/hardware/maynard-z170n-gaming-5.yaml`) captures detailed hardware specs discovered from the machine.
3. **Profile** (`profile_infra.yaml`) ties everything together—endpoint, hardware, roles, services, and drift status—using template references into the inventory.

This three-layer separation keeps hardware discovery, connection details, and service intent independently maintainable.

### Model Serving

The node currently loads `qwen2.5-coder-7b` on port 8080 via `llama-server`. This is a 7-billion-parameter code-focused model suited to the node's GTX 1080 Ti (11 GB VRAM) and its tier-1-fast-tactician role for rapid code generation.

### Expansion Path

Two empty DIMM slots allow RAM upgrades up to 64 GB. The `code-scout` future role may require additional model capacity or a second service, but no future services are currently defined (`future: []` in the services block).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.homelab.local`). |
| **IaC** | Infrastructure as Code—managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model—a neural network trained on text that can generate, complete, and reason about language. |
| **RAM** | Random Access Memory—volatile working memory; more RAM allows larger models to load. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **VRAM** | Video RAM—memory on a GPU; determines how large a model can fit entirely on the graphics card. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the standard RAM type for this platform. |
| **MT/s** | Mega Transfers per second—measures memory speed; higher is faster. |
| **Drift** | The gap between defined intent (what the config says should be true) and detected reality (what the machine actually shows). |
| **Systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for quick, low-latency inference—first responder for fast tasks. |
| **Bare-metal inference** | Running AI models directly on physical hardware rather than inside a VM or container, maximizing performance. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **GTX 1080 Ti** |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:10 PM EST.*
