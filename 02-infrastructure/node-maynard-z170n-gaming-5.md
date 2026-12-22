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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker availability—all resolved at render time.

### Role Definitions

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly, confirming no drift. The `code-scout` role is listed under `future` and is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 |
| Unit | Templated via inventory |
| State (defined) | enabled |
| State (detected) | running |
| Model | qwen2.5-coder-7b |

The `llama-server` service is enabled at boot and confirmed running. The loaded model is `qwen2.5-coder-7b`, served on port 8080. The `future` services list is empty—no additional services are planned at this time.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed that the node is running the expected service with the expected model.

## Deployment & Wiring

### Network & Endpoint

The node's endpoint configuration is fully templated:

- **Address**: `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → resolves to `192.168.1.103`
- **SSH Port**: `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}`
- **FQDN**: `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}`

All values are sourced from `~/homelab-iac/inventory.json`, keeping the infrastructure profile DRY and environment-agnostic.

### Service Unit

The `llama-server` systemd unit is referenced via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. The unit is set to `enabled`, meaning it starts automatically on boot. The detected state confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Hardware Detail File

A dedicated hardware YAML file exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing a hardware inventory layer separate from the service-level declarations in `profile_infra.yaml`.

### Inventory Snapshot

The current inventory snapshot is dated **2026-12-03T13:50:21Z**. All templated values resolve against this snapshot, ensuring consistency between the [IaC](/glossary#iac) repository and the live node state.

### Comparison with Cluster Peers

Within the homelab, `maynard-Z170N-Gaming-5` serves as the fast, code-focused inference node. Its sibling `agx-orin` runs a larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) and hosts additional services (Qdrant, raphael-rag), acting as the **tier-2-deep-strategist**. The two nodes complement each other: maynard handles quick code completions, while agx-orin handles deeper reasoning and retrieval-augmented generation.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical stick of RAM that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **IaC** | Infrastructure as Code—the practice of managing servers through declarative config files rather than manual setup. |
| **LLM** | Large Language Model—a neural network trained on text that can generate, complete, and reason about language. |
| **RAG** | Retrieval-Augmented Generation—an architecture that combines an LLM with a vector database to ground responses in retrieved documents. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files that define how services start. |
| **Unit** | A systemd unit file—configuration that tells systemd how to start, stop, and monitor a service. |
| **Drift** | The difference between declared intent (defined) and observed reality (detected). Zero drift means they match. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for low-latency, quick-turnaround inference tasks. |
| **Bare-metal inference** | Running model inference directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or scouting workflows (not yet active). |
| **YAML** | Yet Another Markup Language—a human-readable data serialization format widely used in configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:49 AM EST.*
