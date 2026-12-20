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
| Model | `qwen2.5-coder-7b` |

The service is defined once in `profile_infra.yaml` with templated port and unit references. Discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics defined in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**. All three status dimensions (defined, detected, future) are set to `active`. The loaded model on port 8080 is `qwen2.5-coder-7b`, matching the detected service state exactly.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`. The node is registered (`registered: true`), meaning discovery and monitoring systems actively track it.

### Systemd Service

The `llama-server` service runs as a systemd unit (the node's init system is templated via inventory). The unit name itself is resolved from `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the profile portable across environments. The service is set to `enabled`, ensuring it starts on boot.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and memory speeds—providing the ground truth for hardware discovery and capacity planning.

### Integration Points

The node exposes an OpenAI-compatible API on port 8080 via `llama-server`. Other homelab nodes (such as `agx-orin`) also run `llama-server` on the same port but with different models, enabling role-based routing across the cluster. The `qwen2.5-coder-7b` model on this node is purpose-built for code tasks, distinguishing it from larger general-purpose models elsewhere.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, the node can be upgraded to 64 GB by populating ChannelA-DIMM1 and ChannelB-DIMM1 with matching DDR4 modules. This would enable larger model weights or multiple concurrent model loads if the `code-scout` role materializes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete hostname including domain suffix (e.g., `maynard.local`) |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format used for configuration files |
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the current mainstream RAM standard |
| **MT/s** | Mega Transfers per second—measures memory bandwidth (often loosely called "MHz") |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots |
| **x86_64** | 64-bit instruction set architecture used by Intel and AMD desktop CPUs |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **drift** | The difference between declared intent (defined) and observed reality (detected); zero drift means perfect alignment |
| **IaC** | Infrastructure as Code—managing servers through declarative config files rather than manual setup |
| **GPU** | Graphics Processing Unit—a specialized processor optimized for parallel workloads like AI inference |
| **LLM** | Large Language Model—an AI model trained on text to generate and complete language |
| **API** | Application Programming Interface—a protocol allowing software components to communicate |
| **templated** | A value containing a placeholder (e.g., `${INVENTORY.*}`) resolved at runtime from a data source |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:33 AM EST.*
