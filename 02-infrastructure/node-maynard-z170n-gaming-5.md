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

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **tier-1-fast-tactician** designation positions this node as the go-to for quick, latency-sensitive inference tasks, complementing the **tier-2-deep-strategist** role on `agx-orin`.

### Service Definition

The node runs one declared service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State | enabled |
| Model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080 with the `qwen2.5-coder-7b` model loaded. The `future` services list is empty—no additional services are planned.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | :8080 → qwen2.5-coder-7b |

Zero drift means the node's observed reality matches operator intent perfectly. The discovery process has confirmed that the running configuration aligns with what `profile_infra.yaml` declares.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details—discovered from the machine itself. It serves as the ground truth for hardware inventory and feeds into the templated variables used by `profile_infra.yaml`.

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

The `llama-server` service is declared as **enabled**, meaning it starts automatically on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the unit file reference to be managed centrally in `inventory.json` rather than hardcoded.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Role, service, and status declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware discovery facts |
| `inventory.json` | Templated variable source (IP, ports, etc.) |

The `profile_infra.yaml` uses a `schema_version: '1.0'` and references an `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) to track when inventory data was last captured.

### Comparison with agx-orin

| Aspect | maynard | agx-orin |
|--------|---------|----------|
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Services | llama-server only | llama-server, qdrant, raphael-rag |

The `maynard` node is intentionally lean—single service, single model—focused on fast code completion. The `agx-orin` carries a larger model and additional services (vector DB, RAG pipeline) for deeper reasoning tasks.

### Expansion Path

With two empty [DIMM](/glossary#dimm) slots and a 64 GB maximum capacity, the node has headroom for memory upgrades. The current 16 GB configuration is sufficient for the 7B parameter model on the GTX 1080 Ti's 11 GB [VRAM](/glossary#vram), but additional [RAM](/glossary#ram) could support larger context windows or future model swaps.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that slots into a motherboard |
| **DDR4** | Fourth-generation Double Data Rate SDRAM; the memory standard used here |
| **MT/s** | Mega Transfers per second—measures memory bandwidth (not strictly MHz) |
| **VRAM** | Video RAM—dedicated memory on a GPU, used for model weights and inference |
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix |
| **IaC** | Infrastructure as Code—managing servers via declarative config files |
| **YAML** | Yet Another Markup Language—human-readable config format |
| **Drift** | Mismatch between declared intent

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:17 AM EST.*
