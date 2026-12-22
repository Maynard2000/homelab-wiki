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

Defined and detected roles match exactly, confirming no configuration drift. The **future** role `code-scout` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

Detection confirms `llama-server` is running on port 8080, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—providing the physical inventory layer beneath the logical `profile_infra.yaml` declaration.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the machine. No reconciliation is needed.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are resolved at runtime from `inventory.json`, keeping the profile portable across environments.

### Service Unit

The `llama-server` service is declared with `state: enabled`, meaning it starts on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`. Detection confirms the service is actively running, so the unit is both enabled and operational.

### Model Serving

The node serves `qwen2.5-coder-7b` on port 8080. This is a 7-billion parameter code-specialized model from the Qwen 2.5 family, well-suited to the GTX 1080 Ti's 11 GB VRAM. The model is loaded and accessible at the node's IP on the standard inference port.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Logical role, service, and status declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Physical hardware inventory |

The `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) records when the last discovery pass refreshed detected state.

### Comparison with Cluster Peers

Unlike `agx-orin` which runs three services (qdrant, raphael-rag, llama-server) with a 35B parameter model, `maynard-Z170N-Gaming-5` is intentionally lean—single service, single model, focused on fast code completion. This separation of concerns keeps inference latency low for interactive coding tasks while heavier strategic reasoning is offloaded to the tier-2 node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—a standard form factor for RAM sticks |
| **DDR4** | Fourth-generation Double Data Rate SDRAM; current mainstream memory type |
| **MT/s** | Mega Transfers per second; measures memory bandwidth speed |
| **FQDN** | Fully Qualified Domain Name; the complete hostname with domain suffix |
| **IaC** | Infrastructure as Code; managing servers via declarative config files |
| **VRAM** | Video RAM; memory on a GPU used for model weights and inference |
| **YAML** | YAML Ain't Markup Language; human-readable config file format |
| **Drift** | Mismatch between declared intent and observed reality on a node |
| **Tier-1-fast-tactician** | Role label for a low-latency, quick-response inference node |
| **Bare-metal inference** | Running model inference directly on hardware without containers |
| **Code-scout** | Planned future role for automated code review workflows |
| **llama-server** | A lightweight HTTP server for running GGUF-format language models |
| **qwen2.5-coder-7b** | A 7B parameter code-specialized LLM from Alibaba's Qwen 2.5 family |
| **State semantics** | Rules defining how defined/detected/future states interact in drift calculations |

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:41 AM EST.*
