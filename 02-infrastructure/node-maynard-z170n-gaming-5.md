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
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 with the `qwen2.5-coder-7b` model loaded. The loaded model is recorded in the status block as `:8080 -> qwen2.5-coder-7b`.

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no role drift exists. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

Zero drift means the node's observed state matches its declared intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network Endpoints

| Endpoint | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API | Port 8080 (llama-server) |

All endpoint values are resolved at runtime from `inventory.json` in the `~/homelab-iac` repository. The inventory snapshot date is **2026-12-03T13:50:21Z**.

### Systemd Service

The `llama-server` runs as a systemd unit (the node's init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`). The unit name itself is also templated through inventory, keeping the profile portable across environments. The service is declared `enabled`, meaning it starts on boot, and discovery confirms it is `running`.

### Hardware Detail File

A dedicated hardware YAML exists at `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, DIMM slot population, and part numbers—separate from the role/service definitions in `profile_infra.yaml`. This separation keeps hardware discovery data distinct from operator-authored intent.

### IaC Repository Layout

| Path | Purpose |
|------|---------|
| `~/homelab-iac/profile_infra.yaml` | Node roles, services, drift status |
| `~/homelab-iac/inventory.json` | Runtime-resolved values (IP, RAM, OS) |
| `~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml` | Hardware discovery facts |

The `schema_version` is `1.0`. The `state_semantics` block defines three tiers: **defined** (operator-authored, authoritative), **detected** (machine-observed, read-only), and **future** (planned, excluded from drift). This node satisfies all three tiers cleanly.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

The maynard node is the only compute node currently showing zero drift and a confirmed running service with a loaded model.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `maynard.local`). |
| **IaC** | Infrastructure as Code — managing servers and services through declarative config files rather than manual setup. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and complete language. |
| **MT/s** | Mega Transfers per second — memory speed metric; higher is faster. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in external documents to improve answers. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Systemd** | The init system and service manager on most modern Linux distributions; controls what starts at boot. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for quick, low-latency inference responses. |
| **Bare-metal inference** | Running AI model inference directly on physical hardware, not inside a container or VM. |
| **Drift** | The gap between what

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:32 PM EST.*
