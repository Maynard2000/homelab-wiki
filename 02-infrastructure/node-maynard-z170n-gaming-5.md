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
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The service is defined once in the `services.defined` block and confirmed by discovery in `services.detected`. The port is templated in the definition but resolves to **8080** at runtime. The systemd unit name is also templated, meaning the actual unit file name is managed through the inventory rather than hardcoded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

The node reports **zero drift**. All three status dimensions align:

- **Defined:** active
- **Detected:** active
- **Future:** active

The loaded model on port 8080 is `qwen2.5-coder-7b`, matching the detected service entry.

## Deployment & Wiring

### Network & Endpoint

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM Port | 8080 |

All endpoint values are resolved from `inventory.json` at deploy time. The node is reachable on the local network at `192.168.1.103`.

### Systemd Service

The `llama-server` service is managed as a systemd unit. The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the actual unit filename to be set in inventory without modifying the profile. The service is set to `enabled`, meaning it starts on boot. The init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Full node declaration, roles, services, drift status |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware inventory (memory slots, BIOS, board details) |

The hardware YAML captures low-level details like DIMM slot population, BIOS version, and board vendor. The profile YAML handles higher-level concerns: roles, service definitions, and drift tracking.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All `${INVENTORY.*}` references resolve against this snapshot.

### Docker Status

Docker availability is declared via `${INVENTORY.maynard-Z170N-Gaming-5.docker}`. The node runs `llama-server` as a bare-metal systemd service rather than a containerized workload, consistent with its `bare-metal-inference` role.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files (YAML/JSON) instead of manual setup. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name for a host (e.g., `maynard.homelab.local`). |
| **DIMM** | **Dual In-line Memory Module** — a physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | **Double Data Rate 4 SDRAM** — the current-generation RAM standard for this platform. |
| **MT/s** | **Mega Transfers per second** — how many times per second the memory transfers data; 2133 MT/s is the effective speed here. |
| **BIOS** | **Basic Input/Output System** — firmware that initializes hardware before the OS boots. |
| **Drift** | The gap between *defined* intent (what you declared) and *detected* reality (what the machine actually is). Zero drift = perfect alignment. |
| **Systemd** | The init system and service manager on most modern Linux distros; manages startup, restarts, and logging of services. |
| **Bare-metal** | Running software directly on hardware without a hypervisor or container layer. |
| **Tier-1-fast-tactician** | Homelab role label for a node optimized for fast, low-latency inference—typically smaller models on capable GPUs. |
| **Code-scout** | Planned future role for automated code review or scouting workflows. |
| **qwen2.5-coder-7b** | A 7-billion-parameter code-focused language model from the Qwen family, optimized for programming tasks. |
| **GTX 1080 Ti** | NVIDIA's Pascal-generation GPU with 11 GB VRAM, capable of running 7B-parameter models at good speed. |
| **Schema

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:50 AM EST.*
