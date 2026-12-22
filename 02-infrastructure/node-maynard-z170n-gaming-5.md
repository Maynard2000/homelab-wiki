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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability.

### Role Assignment

| Category | Roles |
|----------|-------|
| Defined (intent) | tier-1-fast-tactician, bare-metal-inference |
| Detected (reality) | tier-1-fast-tactician, bare-metal-inference |
| Future (planned) | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node declares a single service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |
| Detected model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is **running** on port 8080, serving `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, and part numbers—providing the ground truth for hardware discovery and inventory reconciliation.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

All endpoint values are resolved at deploy time from `inventory.json`, keeping secrets and environment-specific values out of the profile definition.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it should start on boot via its systemd unit. The unit name is templated (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), allowing the actual unit file name to vary by environment without changing the profile.

### Drift Monitoring

The status block tracks three dimensions:

| Dimension | State |
|-----------|-------|
| Defined | active |
| Detected | active |
| Drift | none |

Zero drift means the node's observed reality matches the operator's declared intent. Any divergence—such as a stopped service, changed port, or missing model—would be flagged in the `drift` field during the next discovery cycle.

### Inventory Snapshot

The current `profile_infra.yaml` snapshot is dated **2026-12-03T13:50:21Z**. The IaC repository lives at `~/homelab-iac`, and all node definitions follow schema version `1.0`.

### Comparison with agx-orin

For context, the homelab's other inference node `agx-orin` runs a larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) on ARM architecture with 3 services (qdrant, raphael-rag, llama-server). The maynard node is leaner—single service, x86_64, focused on fast code completion rather than deep strategic reasoning.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks that plug into a motherboard. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM; the memory type used on this board. |
| **MT/s** | Mega Transfers per second—a measure of memory bandwidth speed. Higher is faster. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) identifying a machine on a network. |
| **IaC** | Infrastructure as Code—the practice of managing servers via declarative config files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text to generate, complete, or reason about language. |
| **GPU** | Graphics Processing Unit—a specialized processor excelling at parallel math, repurposed here for AI inference. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **Drift** | The gap between what is declared (intent) and what is observed (reality) on a live system. |
| **Systemd unit** | A service definition file managed by systemd, Linux's init system, controlling how daemons start and stop. |
| **Tier-1-fast-tactician** | A homelab role label meaning this node handles quick, latency-sensitive inference tasks. |
| **Bare-metal inference** | Running AI models directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or code-quality scanning workflows. |
| **Schema version** | A version tag on the profile file ensuring parsers and tools interpret the structure correctly. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:39 AM EST.*
