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

The node carries three role tiers:

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

Detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts: vendor strings, BIOS version/date, full DIMM slot inventory with manufacturer codes and part numbers, and memory speed negotiation details. It serves as the ground-truth reference for physical hardware audits.

## Deployment & Wiring

### Network & Access

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | (from inventory) |
| FQDN | (from inventory) |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are resolved from `inventory.json` at template-render time. The `llama-server` API is exposed on port 8080 for inference requests.

### Service Management

The `llama-server` service is declared with `state: enabled` in `profile_infra.yaml`, meaning it should start automatically on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, resolving from the inventory file. Detected state confirms the service is actively running.

### Drift Monitoring

The node's status block tracks three dimensions:

- **Defined**: active (operator intent)
- **Detected**: active (machine-observed reality)
- **Future**: active (planned state)
- **[Drift](/glossary#drift)**: none

Zero drift means the node's actual running state matches the declared intent perfectly. The discovery process refreshes the `detected` fields automatically; any mismatch would surface as a drift flag.

### Integration with Homelab

This node complements the **agx-orin** (`tier-2-deep-strategist`), which runs a larger model (`Qwen4-35B-A3B`). The maynard node handles fast, lightweight code tasks while agx-orin manages deeper strategic reasoning. Together they form a tiered inference architecture where latency-sensitive workloads route to maynard and complex tasks route to agx-orin.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All configuration templates reference this snapshot for resolution.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that slots into a motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM; the memory standard used here |
| **MT/s** | Mega Transfers per second; measures memory bandwidth speed |
| **FQDN** | Fully Qualified Domain Name; the complete hostname with domain suffix |
| **SSH** | Secure Shell; encrypted protocol for remote terminal access |
| **LLM** | Large Language Model; AI model that generates text/code |
| **GPU** | Graphics Processing Unit; parallel processor used here for AI inference |
| **BIOS** | Basic Input/Output System; firmware that initializes hardware at boot |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **Bare-metal** | Running directly on hardware without a hypervisor or container layer |
| **Code-scout** | Planned future role for automated code review/scouting tasks |
| **Systemd unit** | A service definition file managed by systemd (Linux init system) |
| **IaC** | Infrastructure as Code; declaring server configs in version-controlled files |
| **YAML** | Yet Another Markup Language; human-readable config file format |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:37 PM EST.*
