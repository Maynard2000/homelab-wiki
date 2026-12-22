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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **tier-1-fast-tactician** designation places this node in the fast-response tier of the homelab's inference hierarchy, complementing the **tier-2-deep-strategist** role on `agx-orin`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

Detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery pipeline has confirmed alignment across roles, services, and operational state.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the infrastructure profile portable across environments.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing unit naming to be managed centrally in the inventory file rather than hardcoded in the profile.

### Hardware Declaration

The hardware specs in `profile_infra.yaml` are split between static values (CPU model, architecture, accelerator) and templated values (memory, OS, init, Docker). This hybrid approach means:

- **Static**: CPU (`Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz`), arch (`x86_64`), accelerator (`NVIDIA GeForce GTX 1080 Ti`)
- **Templated**: `memory_gb`, `os`, `init`, `docker` — all resolved from inventory

### Node YAML Hardware File

Detailed hardware telemetry lives in `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, which captures board vendor, BIOS version/date, full memory slot enumeration, and system identification data. This file serves as the ground truth for hardware discovery and is separate from the role/service declarations in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All `${INVENTORY.*}` references resolve against this snapshot, ensuring consistent state across the infrastructure-as-code repository.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical form factor of RAM sticks that plug into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs per second. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **GPU** | Graphics Processing Unit — a specialized processor used here for accelerating ML inference. |
| **LLM** | Large Language Model — the AI model class served by `llama-server` on this node. |
| **SSH** | Secure Shell — the protocol used for remote terminal access to the node. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for low-latency, quick-response inference tasks. |
| **Bare-metal-inference** | Running inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how daemons start/stop. |
| **Inventory** | A JSON file (`inventory.json`) holding per-node runtime values that templates reference at deploy time. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 07:57 AM EST.*
