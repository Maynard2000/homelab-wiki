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

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly, confirming no configuration drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed all services, ports, and states align with the authoritative definition.

## Deployment & Wiring

### Network Endpoint

The node's network identity is fully templated from `inventory.json`:

- **IP Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH Port**: `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

### Service Port

`llama-server` listens on port **8080**, the same port used by `llama-server` on `agx-orin`. This is consistent across the homelab—each node runs its own inference endpoint on 8080, differentiated by host address rather than port number.

### Systemd Unit

The service unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The unit is declared as `enabled`, meaning it starts automatically on boot. The detected state confirms it is actively running.

### Hardware Declaration

A dedicated hardware file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`, capturing low-level system details:

- **System vendor**: Gigabyte Technology Co., Ltd.
- **Product name**: Z170N-Gaming 5
- **[BIOS](/glossary#bios) version**: F5, dated 04/25/2016

This file feeds the hardware specs referenced in `profile_infra.yaml` and provides the authoritative source for memory slot topology, DIMM part numbers, and board identification.

### IaC Repository Structure

The node's configuration lives within the `~/homelab-iac` repository. The inventory snapshot date is **2026-12-03T13:50:21Z**. All templated values resolve at deploy time from `inventory.json`, keeping secrets and environment-specific values out of the committed YAML.

### Comparison with agx-orin

| Aspect | maynard | agx-orin |
|--------|---------|----------|
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Arch | x86_64 | aarch64 |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| Services | 1 (llama-server) | 3 (qdrant, raphael-rag, llama-server) |

The maynard node is purpose-built for fast, focused code inference. The agx-orin carries a broader service stack including vector database and [RAG](/06-learning/how-rag-works) capabilities.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick inserted into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module performs each second. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means perfect alignment. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how daemons start, stop, and restart. |
| **Bare-metal** | Running directly on physical hardware without a hypervisor or virtualization layer. |
| **Tier-1-fast-tactician** | Homelab role designation for a node optimized for low-latency, quick-response inference tasks. |
| **Code-scout** | Planned future role for automated code review or scouting workflows (not yet active). |
| **llama-server** | An HTTP server that hosts and serves GGUF-format language

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:48 PM EST.*
