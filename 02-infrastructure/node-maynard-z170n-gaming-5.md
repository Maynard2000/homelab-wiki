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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics defined in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the node's observed state matches operator intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network & Access

The node is reachable at `192.168.1.103` over SSH. The SSH port and FQDN are managed through `inventory.json` and templated into `profile_infra.yaml` via `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` and `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` respectively.

### Service Wiring

The `llama-server` service listens on port **8080** and is managed as a systemd unit (the unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The service is set to `enabled`, ensuring it starts automatically on boot.

### Hardware Detail File

A dedicated hardware profile exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware ground truth separate from the role/service definitions in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot stored in `~/homelab-iac/inventory.json`.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only fully drift-free inference node in the homelab, making it a reliable fast-path for code-focused LLM tasks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language. |
| **GPU** | Graphics Processing Unit — a specialized processor originally for graphics, now widely used for AI inference acceleration. |
| **DDR4** | Double Data Rate 4 — a type of synchronous dynamic random-access memory (RAM). |
| **MT/s** | Mega Transfers per second — a measure of memory data transfer rate. |
| **DIMM** | Dual Inline Memory Module — a physical RAM stick that plugs into a motherboard slot. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot before the OS loads. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **Drift** | The difference between *defined* (operator intent) and *detected* (observed reality) state. Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for low-latency, fast-response inference tasks. |
| **Bare-metal inference** | Running AI models directly on physical hardware without a hypervisor or container abstraction layer. |
| **Code-scout** | A planned future role for automated code review or code-quality scouting workflows. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format commonly used for configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:42 AM EST.*
