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
| Loaded model | `qwen2.5-coder-7b` |

The service is defined with a templated unit name and port, resolved at deploy time from the inventory. Detection confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | **none** |

This node is fully converged. The operator's declared intent matches the machine-observed reality exactly.

## Deployment & Wiring

### Network & Access

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API port | 8080 |

All endpoint details are resolved from `inventory.json` at provisioning time. The node is reachable on the local network at `192.168.1.103`.

### Systemd Service

The `llama-server` service is managed as a systemd unit (the node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit is set to `enabled`, meaning it starts automatically on boot. The unit name itself is templated from inventory, allowing flexible naming across the fleet.

### IaC Repository Layout

The node's configuration lives across two key files in `~/homelab-iac`:

- **`profile_infra.yaml`** — declares the node's roles, services, hardware specs, and drift status. This is the authoritative intent document.
- **`hardware/maynard-z170n-gaming-5.yaml`** — stores low-level hardware discovery data (memory slots, BIOS version, board vendor). This file is machine-generated from hardware probing.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, using schema version **1.0**. All `${INVENTORY.*}` references resolve against this snapshot.

### Registration

The node is marked `registered: true`, meaning it is actively tracked in the homelab fleet. Contrast this with `agx-orin`, which is `registered: false` and currently unreachable—highlighting that `maynard-Z170N-Gaming-5` is a fully operational, production-grade node.

### Model Serving

The node currently serves a single model:

- **`qwen2.5-coder-7b`** — a 7-billion parameter code-focused language model, served via `llama-server` on port 8080.

This aligns with the node's role as a fast, low-latency code generation endpoint. The GTX 1080 Ti's 11 GB VRAM is sufficient for a 7B parameter model at quantized precision.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot before the OS loads. |
| **DDR4** | Double Data Rate 4 — a generation of RAM offering higher bandwidth than DDR3. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that slots into the motherboard. |
| **Drift** | The gap between *defined* (operator intent) and *detected* (machine reality) state. Zero drift means perfect convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `host.lan`). |
| **IaC** | Infrastructure as Code — managing servers via declarative config files instead of manual setup. |
| **LLM** | Large Language Model — an AI model trained on text to generate, complete, and reason about language. |
| **MT/s** | Mega Transfers per second — a measure of memory speed; higher is faster. |
| **RAM** | Random Access Memory — volatile working memory the CPU uses during operation. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages startup and running services. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for fast, low-latency inference tasks. |
| **VRAM** | Video RAM — dedicated memory on a

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:09 AM EST.*
