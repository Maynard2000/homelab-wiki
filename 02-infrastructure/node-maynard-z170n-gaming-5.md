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

The service is defined with a templated unit name and port, resolved at deploy time from inventory. The detected state confirms the service is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed runtime state matches the operator-authored intent exactly. This is the target state for all homelab nodes.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and memory speeds—discovered via hardware probing. It serves as the ground truth for physical hardware attributes, complementing the higher-level service and role definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved from `inventory.json` at profile load time, keeping the YAML portable across environments.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (state: `enabled` means it starts on boot). The unit file name is templated via inventory, allowing consistent naming across nodes that run the same service. The model `qwen2.5-coder-7b` is loaded at service start and exposed on the same port.

### Inventory & IaC Structure

```
~/homelab-iac/
├── inventory.json                          # Runtime values (IP, ports, RAM)
├── profile_infra.yaml                     # Node definitions & roles
└── hardware/
    └── maynard-z170n-gaming-5.yaml        # Probed hardware specs
```

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the current inventory state was captured. The `schema_version` is `1.0`, governing how nodes, roles, services, and status fields are structured.

### Registration

The node is marked `registered: true`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. Unregistered nodes (like `agx-orin`) are excluded from active monitoring.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **IaC** | Infrastructure as Code—managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text to generate, complete, and reason about language. |
| **MT/s** | Mega Transfers per second—memory bandwidth metric; higher is faster. DDR4-2133 means 2133 MT/s. |
| **RAG** | Retrieval-Augmented Generation—technique where an LLM pulls in external documents at query time to improve accuracy. |
| **SSH** | Secure Shell—encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start. |
| **Unit file** | A systemd configuration file (`.service`) that declares how a service starts, stops, and restarts. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role label for a node optimized for quick, low-latency inference—first responder for code tasks. |
| **Bare-metal inference** | Running AI models directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or scouting workflows (not yet active). |
| **DIMM** | Dual In-line Memory Module—a physical RAM stick inserted into a motherboard slot. |
| **GGUF** | A file format for storing quantized LLM weights, used by llama.cpp

---
*Curated by Raphael from Git + RAG on 2026-12-17 03:05 PM EST.*
