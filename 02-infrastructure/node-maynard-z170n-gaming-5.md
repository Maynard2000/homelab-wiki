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
| Unit | `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Loaded model | qwen2.5-coder-7b |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model is reported as `:8080 -> qwen2.5-coder-7b` in the status block.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is listed under `future` and is excluded from drift calculations per the schema's `state_semantics`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

The node reports **zero drift**. Defined intent, detected reality, and future state all agree on `active`. This is the cleanest possible status in the homelab inventory.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, per-slot memory details including manufacturer codes and part numbers—separate from the role/service definitions in `profile_infra.yaml`. This separation keeps hardware discovery data distinct from operator-authored intent.

## Deployment & Wiring

### Network Endpoint

| Property | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → `192.168.1.103` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |

All endpoint values are templated from `inventory.json`, meaning the node's network identity is managed centrally. Changing the IP or SSH port requires updating only the inventory file, not the profile.

### Service Wiring

The `llama-server` service is wired as follows:

- **Port**: Templated in `profile_infra.yaml` via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}`, resolved to **8080** at runtime.
- **Systemd unit**: Templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, defined as `enabled` in the declared state.
- **Model**: `qwen2.5-coder-7b` is loaded and serving on port 8080, confirmed by both the `detected` services block and the `loaded_models` status field.

### Inventory Source

The canonical inventory lives at `~/homelab-iac/inventory.json` within the `~/homelab-iac` repository. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All `${INVENTORY.*}` references in `profile_infra.yaml` resolve against this file, making it the single source of truth for node-specific values like IP, RAM, OS, and service ports.

### Registration

The node is marked `registered: true`, meaning it is actively tracked by the homelab's discovery and drift-detection pipeline. Discovery has successfully reached the node, confirmed its roles, detected the running `llama-server` service, and read the loaded model—all contributing to the zero-drift status.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name—the complete domain name identifying a node on the network (e.g., `maynard.local`). |
| **GPU** | Graphics Processing Unit—a processor optimized for parallel math, used here for AI model inference. |
| **IaC** | Infrastructure as Code—the practice of managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model—an AI model trained on text data to generate, complete, and reason about language. |
| **MT/s** | Mega Transfers per second—a measure of memory speed. Higher is faster; this node runs at 2133 MT/s. |
| **RAG** | Retrieval-Augmented Generation—an architecture where an LLM pulls in external knowledge before answering. |
| **SSH** | Secure Shell—a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **YAML** | Yet Another Markup Language—a human-readable config file format using indentation for structure. |
| **Drift** | The gap between what is *defined* (intended config) and what is *detected* (actual running state). Zero drift means perfect alignment. |
| **Defined / Detected / Future** | Three-state model in `profile_infra.yaml`: **defined** = operator intent (author

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:22 AM EST.*
