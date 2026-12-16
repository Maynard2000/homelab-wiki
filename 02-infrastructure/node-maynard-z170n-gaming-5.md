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

The service is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently **running** on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active

This clean state means the machine's observed reality matches operator-authored intent exactly. The loaded model on port 8080 (`qwen2.5-coder-7b`) matches the detected service definition.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing a ground-truth reference for hardware audits and capacity planning.

## Deployment & Wiring

### Network Endpoint

| Attribute | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, following the same convention used across other inference nodes in the homelab (e.g., `agx-orin` also serves on 8080).

### Service Management

The `llama-server` runs as a systemd unit (state: enabled). The unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, allowing the actual unit filename to be managed centrally in `inventory.json` rather than hardcoded in the profile.

### IaC Integration

The node participates in the homelab's Infrastructure-as-Code pipeline:

1. **Inventory source:** `~/homelab-iac/inventory.json` provides all templated values.
2. **Profile declaration:** `profile_infra.yaml` defines intent (roles, services, expected state).
3. **Discovery layer:** Automated detection refreshes the `detected` fields, comparing reality against intent.
4. **Drift calculation:** The `status.drift` field reports `none` when defined and detected states align.

### Registration

The node is marked `registered: true`, confirming it is an active participant in the homelab's managed fleet. It is not orphaned or decommissioned.

### Future Expansion

The `future` role of **code-scout** is declared but excluded from drift calculations per the schema's `state_semantics`. When activated, this role will likely involve automated code review workflows, leveraging the node's existing `qwen2.5-coder-7b` model. No future services are currently declared (`future: []`).

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream RAM standard |
| **MT/s** | Mega Transfers per second — memory speed metric |
| **GPU** | Graphics Processing Unit — parallel processor used here for AI inference acceleration |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot |
| **systemd** | Linux init system and service manager — handles starting/stopping daemons |
| **drift** | Mismatch between declared intent and observed reality on a node |
| **tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **bare-metal-inference** | Running AI models directly on hardware without containerization overhead |
| **code-scout** | Planned future role for automated code review/scouting tasks |
| **llama-server** | A lightweight HTTP server for running LLMs locally, exposing an OpenAI-compatible API |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model fine-tuned for code generation tasks |
| **inventory.json** | Central JSON file storing per-node facts (IP, RAM, OS) referenced by templates |
| **profile_infra.yaml** | The master YAML declaring all nodes' roles, services, and expected state |

---
*Curated by Raphael from Git + RAG on 2026-12-16 05:14 PM EST.*
