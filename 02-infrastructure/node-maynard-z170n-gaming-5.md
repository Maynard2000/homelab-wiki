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

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State | enabled |
| Model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080 serving `qwen2.5-coder-7b`. The `future` services list is empty—no additional services are planned for this node at this time.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Drift | none |
| Loaded models | `:8080` → qwen2.5-coder-7b |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed all services are running as expected.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, and DIMM part numbers—providing a ground-truth reference for hardware audits and upgrade planning.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The LLM inference API is exposed on port **8080**, consistent with the homelab-wide convention for `llama-server` instances (the `agx-orin` node also serves on 8080).

### Systemd Service

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot via [systemd](#learning-corner-acronyms-tlas--key-concepts). The unit file name is templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the actual unit name centralized in `inventory.json` rather than hardcoded in the profile.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Role, service, and status declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Low-level hardware inventory |

The `inventory.json` file serves as the single source of truth for templated values (IP, SSH port, RAM, OS, init system, Docker version, service ports/units). This separation keeps `profile_infra.yaml` portable and avoids duplicating environment-specific values.

### Comparison with agx-orin

For context, `maynard-Z170N-Gaming-5` is the **tier-1-fast-tactician** (code-focused, 7B model on a GTX 1080 Ti), while `agx-orin` is the **tier-2-deep-strategist** (serving a 35B MoE model on an NVIDIA Jetson AGX Orin with additional services like Qdrant and raphael-rag). The tier-1 node prioritizes speed and code quality; the tier-2 node handles deeper reasoning and multi-service workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix. |
| **IaC** | Infrastructure as Code—managing servers through declarative config files rather than manual setup. |
| **LLM** | Large Language Model—the AI model family served by `llama-server`. |
| **MoE** | Mixture of Experts—an LLM architecture that activates only a subset of parameters per token (relevant to the agx-orin's 35B model, not this node). |
| **systemd** | The init system and service manager on most modern Linux distributions; handles auto-starting services on boot. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference—typically code generation. |
| **Bare-metal-inference** | Running inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:18 PM EST.*
