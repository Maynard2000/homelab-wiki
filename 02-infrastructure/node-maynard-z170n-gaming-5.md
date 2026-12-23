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

Defined and detected roles match exactly, confirming no configuration drift. The `code-scout` role is planned but excluded from drift calculations per the homelab's state semantics.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

The detected state confirms `llama-server` is running on port 8080, serving model `qwen2.5-coder-7b`. The loaded models list shows `:8080 -> qwen2.5-coder-7b`, matching the detected service entry.

### Status & Drift

The node's status block reports:

- **Defined**: active
- **Detected**: active
- **Future**: active
- **[Drift](/glossary#drift)**: none

Zero drift means the operator's declared intent in `profile_infra.yaml` perfectly matches what discovery tooling observes on the machine. No reconciliation is needed.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details including manufacturer codes and part numbers—providing a hardware inventory layer separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network & Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | (from inventory) |
| FQDN | (from inventory) |
| LLM API Port | 8080 |

The endpoint details are templated from `inventory.json`, keeping sensitive or environment-specific values out of the committed YAML. The node is reachable on the local network at `192.168.1.103`.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The unit file name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, resolving at deploy time from the inventory. The service is detected as `running`, confirming successful startup.

### Model Serving

The node serves `qwen2.5-coder-7b`—a 7-billion parameter code-focused language model. This is a smaller, faster model compared to the `Qwen4-35B-A3B` variant running on `agx-orin`, fitting the tier-1-fast-tactician role of providing quick responses for code tasks.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

- **`profile_infra.yaml`** — Role definitions, service declarations, status tracking, and drift detection
- **`hardware/maynard-z170n-gaming-5.yaml`** — Low-level hardware inventory (board, BIOS, memory slots)

The `inventory.json` file provides runtime values that are injected via template variables, separating static declarations from environment-specific data.

### Comparison with agx-orin

| Aspect | maynard | agx-orin |
|--------|---------|----------|
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Services | 1 (llama-server) | 3 (qdrant, raphael-rag, llama-server) |

The maynard node is purpose-built for fast, focused code inference, while agx-orin handles deeper strategic reasoning and additional services like vector search and [RAG](/06-learning/how-rag-works).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into a motherboard slot |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; higher is faster |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup |
| **RAG** | Retrieval-Augmented Generation — combining LLM responses with retrieved knowledge |
| **LLM** | Large Language Model — the AI model class served by llama-server |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Homelab role for a node optimized for low-latency, quick-response inference |
| **Bare-metal** | Running directly on hardware without a hypervisor or container layer |
| **Code-scout** | Planned future role for automated code review or scouting workflows |
| **Unit** | A systemd unit file — the service definition that controls how a program starts/stops |
| **Inventory** | A JSON file (`inventory.json`) holding environment-specific values injected into templates |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:00 PM EST.*
