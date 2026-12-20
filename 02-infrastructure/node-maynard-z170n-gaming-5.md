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

The service is defined once in `profile_infra.yaml` with its port and systemd unit name pulled from the inventory. Discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded—matching defined intent exactly.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | **none** |
| Loaded models | `:8080 → qwen2.5-coder-7b` |

Zero drift means the node's observed state matches operator-authored intent. No remediation is required.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved at deploy time from `inventory.json`. The node is reachable and registered (`registered: true`).

### Systemd & Init

The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`. The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`) with `state: enabled`, ensuring it starts on boot.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth hardware inventory separate from the role/service declarations in `profile_infra.yaml`.

### Docker Status

Docker availability is declared via `${INVENTORY.maynard-Z170N-Gaming-5.docker}`. The node's role as `bare-metal-inference` indicates it runs inference workloads directly on hardware without containerization.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, captured from `~/homelab-iac`. All templated values resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network |
| **IaC** | Infrastructure as Code—managing infrastructure through machine-readable definition files rather than manual processes |
| **LLM** | Large Language Model—AI model capable of generating and completing text/code |
| **MT/s** | Mega Transfers per second—memory speed metric indicating data bandwidth |
| **RAG** | Retrieval-Augmented Generation—technique combining LLM output with retrieved knowledge |
| **SSH** | Secure Shell—protocol for encrypted remote terminal access |
| **TLA** | Three-Letter Acronym—abbreviation formed from initial letters of a phrase |
| **YAML** | YAML Ain't Markup Language—human-readable data serialization format used in configs |
| **Bare-metal** | Software running directly on physical hardware without a hypervisor or containers |
| **Drift** | Divergence between defined (intended) state and detected (actual) state of a system |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review and scouting workflows |
| **DIMM** | Dual In-line Memory Module—a standard RAM module form factor |
| **x86_64** | 64-bit processor architecture family (Intel/AMD) |
| **Systemd unit** | A service definition file managed by systemd, the Linux init system |

---
*Curated by Raphael from Git + RAG on 2026-12-20 01:26 AM EST.*
