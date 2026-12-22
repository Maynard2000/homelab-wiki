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

Defined and detected roles match perfectly—no drift. The **tier-1-fast-tactician** designation indicates this node handles fast, lightweight inference workloads (as opposed to the heavier tier-2-deep-strategist role on `agx-orin`).

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

Detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is:

```
:8080 -> qwen2.5-coder-7b
```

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

All endpoint values are resolved at runtime from `inventory.json`—no hardcoded addresses in the profile.

### Service Wiring

The `llama-server` service is configured as a systemd unit (state: `enabled`), meaning it starts automatically on boot. The port is templated in the profile but resolves to **8080** in practice. This is the same port convention used across the homelab's inference nodes (`agx-orin` also serves llama-server on 8080), providing a consistent API surface for clients.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, full DIMM slot inventory with manufacturer codes and part numbers. It serves as the ground truth for hardware discovery and is separate from the role/service declarations in `profile_infra.yaml`.

### Relationship to Other Nodes

This node complements `agx-orin` (the tier-2-deep-strategist running a 35B parameter model). The division of labor:

| Node | Role | Model |
|------|------|-------|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | qwen2.5-coder-7b |
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B |

The 7B coder model on the GTX 1080 Ti prioritizes speed for code completion, while the larger model on the Jetson handles deeper reasoning tasks.

### Future Expansion

The `code-scout` role is listed under `future` roles but has no associated service definitions yet. The `future: []` array under services confirms no planned additional services at this time. The two empty DIMM slots provide headroom for a RAM upgrade if larger models are considered for this node.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used here. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a RAM module completes per second. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role label for a node optimized for low-latency, lightweight inference—quick responses over deep reasoning. |
| **Tier-2-deep-strategist** | Homelab role label for a node handling heavier, more capable models for complex reasoning tasks. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or code-quality scouting workflows. |
| **llama-server** | The inference server binary (from llama.cpp) that loads GGUF models and exposes an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp inference—quantized, self-contained, and CPU/GPU portable. |
| **IaC** | Infrastructure as Code—declaring system configuration in version-controlled files rather than manual setup. |
| **Systemd unit** | A service definition file managed by systemd (Linux init system) controlling startup, restart, and dependencies. |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:01 AM EST.*
