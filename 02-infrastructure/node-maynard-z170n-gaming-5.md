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

Defined and detected roles match perfectly—no drift. The **tier-1-fast-tactician** designation places this node as the primary low-latency inference endpoint, complementing the **tier-2-deep-strategist** role on `agx-orin` which handles larger models like `Qwen4-35B-A3B`.

### Service Definition

| Property | Value |
|----------|-------|
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State | enabled |
| Model | qwen2.5-coder-7b |
| Loaded on | :8080 |

The service is defined as `enabled` in intent and detected as `running` in reality. The `llama-server` process binds to port 8080 and serves the `qwen2.5-coder-7b` model—a 7-billion parameter coding-focused language model well-suited to the GTX 1080 Ti's 11 GB VRAM.

### Drift Status

| Field | Defined | Detected | Drift |
|-------|---------|----------|-------|
| Status | active | active | none |
| Future | active | — | excluded |

Zero drift means the node's running state matches its declared intent exactly. The discovery process confirms all services are operational and no configuration changes have occurred outside the [IaC](/glossary#iac) pipeline.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a hardware ground truth separate from the role/service definitions in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, following the same convention used across the homelab (e.g., `agx-orin` also serves llama-server on 8080).

### Service Management

The `llama-server` runs as a systemd unit (state: enabled), meaning it starts automatically on boot. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` in the infrastructure profile, keeping the actual unit filename centralized in `inventory.json` rather than hardcoded across multiple files.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory source**: `~/homelab-iac/inventory.json` provides all templated values
2. **Profile declaration**: `profile_infra.yaml` defines roles, services, and expected state
3. **Hardware truth**: `hardware/maynard-z170n-gaming-5.yaml` captures physical specs
4. **Discovery**: Automated detection refreshes the `detected` fields, comparing against `defined` to surface drift

The schema version is `1.0` with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`. State semantics follow the homelab convention: `defined` is operator-authored intent (authoritative), `detected` is machine-observed reality (read-only), and `future` is planned work excluded from drift calculations.

### Relationship to Other Nodes

This node complements `agx-orin` in a tiered inference architecture:

| Node | Role | Model |
|------|------|-------|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | qwen2.5-coder-7b |
| `agx-orin` | tier-2-deep-strategist | Qwen4-35B-A3B |

The tier-1 node prioritizes speed for code completion tasks, while the tier-2 node handles deeper strategic reasoning with larger models.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|-----------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick form factor used in desktop/server motherboards |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; current standard for this platform |
| **MT/s** | Mega Transfers per second—measures memory bandwidth (how many data transfers occur per second) |
| **VRAM** | Video RAM—memory on the GPU, used to hold model weights during inference |
| **IaC** | Infrastructure as Code—managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix |
| **LLM** | Large Language Model—AI model capable of generating and completing text/code |
| **Drift** | Discrepancy between declared intent (`defined`) and actual running state (`detected`) |
| **Systemd** | Linux init system and service manager; handles starting/stopping services

---
*Curated by Raphael from Git + RAG on 2026-12-21 03:01 PM EST.*
