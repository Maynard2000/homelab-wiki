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
| Service name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no role drift exists. The **code-scout** role is planned but excluded from drift calculations per the homelab's state semantics.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This means the operator's intent (defined in `profile_infra.yaml`) matches the machine-observed reality exactly. No reconciliation is needed.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `inventory.json` → `.ip` |
| SSH port | `inventory.json` → `.ssh_port` |
| FQDN | `inventory.json` → `.fqdn` |
| LLM port | 8080 (detected) |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json` via the templating system. The LLM service listens on port **8080**, consistent with the homelab-wide convention for `llama-server` instances.

### Systemd Unit

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. Based on the homelab convention observed on other nodes (e.g., `llama-server.service` on `agx-orin`), this resolves to `llama-server.service`. The unit is set to `enabled`, ensuring it starts automatically at boot via systemd.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, DIMM slot population, and memory speeds—providing a hardware ground truth separate from the service-level declarations in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot. Any changes to the node's IP, RAM, or service configuration require updating `inventory.json` and re-running the relevant Ansible playbooks to propagate.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

Unlike `agx-orin` (which shows drift and is currently unreachable), `maynard-Z170N-Gaming-5` is fully operational with no discrepancies between intent and reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network. |
| **LLM** | Large Language Model—a neural network trained on text data for generation and completion tasks. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **DIMM** | Dual In-line Memory Module—a standard RAM stick form factor. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM—the memory type used on this platform. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware at boot. |
| **Drift** | The difference between defined intent (what the operator wants) and detected reality (what the machine actually reports). |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference tasks. |
| **Bare-metal inference** | Running model inference directly on hardware without containerization or virtualization. |
| **Code-scout** | A planned future role for automated code review or scouting workflows. |
| **Systemd** | The init system and service manager used on most modern Linux distributions. |
| **Ansible** | An automation tool used to configure and manage homelab infrastructure declaratively. |
| **Inventory.json** | The central JSON file storing per-node facts (IP, RAM, OS, etc.) referenced by templates. |
| **profile_infra.yaml** | The YAML file declaring each node's roles, services, and expected state. |
| **x86_64** | The 64-bit processor architecture standard used by Intel and AMD desktop CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:19 AM EST.*
