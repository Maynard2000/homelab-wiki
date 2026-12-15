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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model is reported as `:8080 -> qwen2.5-coder-7b` in the status block.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

Zero drift means the node's observed state matches the operator-authored intent exactly. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

The node's endpoint is resolved through inventory templates:

- **Address:** `192.168.1.103`
- **SSH port:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN:** Templated via `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

The node is registered (`registered: true`), meaning discovery and monitoring systems actively track it.

### systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments. The service is set to `enabled`, ensuring it starts automatically on boot.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—DMI/SMBIOS data including vendor strings, BIOS version, and per-slot memory details. It serves as the ground truth for hardware discovery and feeds into the templated `memory_gb` and other inventory references.

### GPU & Accelerator

The node's accelerator is an **NVIDIA GeForce GTX 1080 Ti**. This Pascal-architecture GPU provides the compute capability for running the `qwen2.5-coder-7b` model locally. With 16 GB of system RAM and the GPU's VRAM, the node is sized appropriately for a 7B-parameter model at inference time.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, with schema version `1.0`. All node definitions reference this snapshot for consistency.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot before the OS loads. |
| **DDR4** | Double Data Rate 4 — a generation of SDRAM (synchronous dynamic random-access memory) standard. |
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM that plugs into a motherboard slot. |
| **DMI** | Desktop Management Interface — a standard for reporting hardware information (vendor, board, BIOS). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host. |
| **GPU** | Graphics Processing Unit — a specialized processor excelling at parallel math, repurposed here for AI inference. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on text to generate and complete language (e.g., `qwen2.5-coder-7b`). |
| **MT/s** | Mega Transfers per second — the effective data rate of memory; higher means faster bandwidth. |
| **SMBIOS** | System Management BIOS — the data tables (exposed by BIOS/UEFI) describing hardware details. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The init system and service manager on most modern Linux distributions; manages unit files for services. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters, pronounced as a word (e.g., RAM, GPU). |
| **VRAM** | Video RAM — memory on a GPU, used to hold model weights and activations during inference. |
| **x86_64** | A 64-bit CPU architecture (also called amd64), standard for Intel and AMD desktop/server processors. |
| **YAML** | YAML Ain't Markup Language — a human-readable data serialization format used extensively in IaC. |
| **Drift** | The difference between defined intent and detected reality; zero drift

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:39 PM EST.*
