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

### Role Definitions

Roles follow a three-state model aligned with the homelab's drift-detection philosophy:

| State | Roles |
|-------|-------|
| Defined (intent) | tier-1-fast-tactician, bare-metal-inference |
| Detected (reality) | tier-1-fast-tactician, bare-metal-inference |
| Future (planned) | code-scout |

Defined and detected roles match exactly, confirming **zero drift**. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts discovered at build time:

- **System vendor**: Gigabyte Technology Co., Ltd.
- **Product/board name**: Z170N-Gaming 5
- **BIOS version**: F5, dated 04/25/2016
- **Memory slots**: Full DIMM population detail including manufacturer codes (`0420`), part numbers, configured speeds, and empty-slot detection

This file serves as the authoritative hardware reference, separate from the role/service declarations in `profile_infra.yaml`.

### Node Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | none |
| Loaded models | `:8080 -> qwen2.5-coder-7b` |

## Deployment & Wiring

### Network Endpoint

The node's network identity is fully templated from inventory:

- **Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH port**: `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Port

`llama-server` listens on **port 8080**, the standard inference port used across the homelab (the `agx-orin` node also uses 8080 for its `llama-server` instance). This port is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` in the profile and resolves to `8080` at runtime.

### Systemd Unit

The service is managed as a systemd unit, referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The unit state is `enabled`, meaning it starts automatically on boot. The init system and OS are also templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.init}` and `${INVENTORY.maynard-Z170N-Gaming-5.os}`).

### Drift Detection

The homelab's state semantics define three layers:

1. **Defined** — Operator-authored intent; authoritative.
2. **Detected** — Machine-observed reality; read-only, refreshed by discovery.
3. **Future** — Planned work; excluded from drift calculations.

For `maynard-Z170N-Gaming-5`, defined and detected states are in perfect alignment across roles, services, and status. No drift exists.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**, sourced from `~/homelab-iac/inventory.json`. All `${INVENTORY.*}` references resolve against this snapshot at profile-render time.

### Comparison with agx-orin

| Attribute | maynard | agx-orin |
|-----------|---------|----------|
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Services | 1 (llama-server) | 3 (qdrant, raphael-rag, llama-server) |

The `maynard` node is purpose-built for fast, focused code inference, while `agx-orin` handles deeper strategic reasoning and additional services like vector search and RAG.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical stick of RAM inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs per second. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) identifying

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:00 AM EST.*
