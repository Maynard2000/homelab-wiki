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
| State | enabled |
| Model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled` in the profile, meaning it should start on boot. Detection confirms it is currently `running` on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly, contributing to the **zero drift** status. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's state semantics.

### Drift Status

The node's status block reports:

- **Defined:** active
- **Detected:** active
- **Future:** active
- **Drift:** none

This means the machine's observed reality aligns exactly with operator-authored intent. No remediation is needed.

## Deployment & Wiring

### Endpoint Configuration

The node's network identity is resolved through inventory templates:

| Parameter | Template Reference |
|-----------|-------------------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

The resolved IP is `192.168.1.103`. SSH access and FQDN are managed through the central inventory file at `~/homelab-iac/inventory.json`.

### Service Wiring

The `llama-server` service listens on port **8080** and serves the `qwen2.5-coder-7b` model. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the unit definition DRY and centrally managed. The service state is `enabled`, ensuring it starts automatically on boot.

### Hardware Detail File

A dedicated hardware YAML file exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware-level source of truth separate from the service-level profile.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

Unlike `agx-orin`, which reports drift (defined as active but detected as unreachable), `maynard-Z170N-Gaming-5` is fully operational with no discrepancies.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, using schema version **1.0**. All node definitions follow the `defined` / `detected` / `future` state semantics, where `defined` is authoritative operator intent, `detected` is machine-observed reality refreshed by discovery, and `future` is planned work excluded from drift calculations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like ML inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language. |
| **MT/s** | Mega Transfers per second — a measure of memory data transfer rate. |
| **RAG** | Retrieval-Augmented Generation — a technique combining retrieval of relevant documents with LLM generation. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from initial letters of words (e.g., RAM, GPU). |
| **YAML** | YAML Ain't Markup Language — a human-readable data serialization format commonly used for configuration files. |
| **Drift** | The difference between defined intent and detected reality; zero drift means the system matches its declared configuration exactly. |
| **Bare-metal** | Software running directly on physical hardware without a hypervisor or virtualization layer. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick inserted into a motherboard slot. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start and stop. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 12:06 PM EST.*
