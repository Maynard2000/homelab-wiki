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
| Model | `qwen2.5-coder-7b` |

The service is defined with a templated port and unit name in `profile_infra.yaml`, while discovery confirms it is actively running on port 8080 serving the `qwen2.5-coder-7b` model. The loaded model is reported as `:8080 -> qwen2.5-coder-7b`.

### Roles

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the state semantics in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

This node is fully converged: operator intent matches machine-observed reality with no discrepancies.

## Deployment & Wiring

### Network Endpoints

| Endpoint | Source |
|----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API | Port 8080 (llama-server) |

All endpoint values are resolved at runtime from `~/homelab-iac/inventory.json`, keeping the infrastructure profile portable across environments.

### Systemd Service

The `llama-server` service is managed as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). It is set to `enabled` state, meaning it starts automatically on boot. The init system for this node is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`.

### Infrastructure as Code

The node's full definition lives in two files:

- **`profile_infra.yaml`** — Declares roles, services, hardware specs, and status tracking. Uses `schema_version: '1.0'` with an inventory snapshot dated `2026-12-03T13:50:21Z`.
- **`hardware/maynard-z170n-gaming-5.yaml`** — Stores hardware discovery data including memory slot details, BIOS version, and board vendor information.

The `registered: true` flag confirms this node is actively managed in the homelab inventory. Docker status is tracked via `${INVENTORY.maynard-Z170N-Gaming-5.docker}`, indicating containerization awareness in the infrastructure profile even though the node operates as a bare-metal inference server.

### Expansion Path

With two empty DIMM slots and a 64 GB maximum capacity, this node has headroom for memory upgrades. The current 16 GB configuration is sufficient for the 7B parameter model it serves, but upgrading could enable larger models or additional concurrent workloads as the `code-scout` role materializes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node on the network |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **LLM** | Large Language Model — AI model capable of generating and completing text/code |
| **RAM** | Random Access Memory — volatile working memory; 16 GB currently installed |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to the node |
| **TLA** | Three-Letter Acronym — shorthand abbreviation like RAM or GPU |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before OS boot |
| **DDR4** | Double Data Rate 4 — current-generation RAM standard; runs at 2133 MT/s here |
| **MT/s** | Mega Transfers per second — memory speed metric; higher is faster |
| **DIMM** | Dual Inline Memory Module — physical RAM stick that slots into the motherboard |
| **Drift** | Discrepancy between defined intent and detected reality; zero drift = perfect convergence |
| **Systemd** | Init system and service manager for Linux; controls auto-start and service lifecycle |
| **Bare-metal** | Running directly on hardware without a hypervisor or VM layer |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node |
| **Code-scout** | Planned future role for automated code review and scouting workflows |
| **qwen2.5-coder-7b** | A 7-billion parameter code-focused language model from the Qwen family |
| **GTX 1080 Ti** | NVIDIA Pascal-architecture GPU with 11 GB VRAM used for model inference |
| **Schema version** | Version tag on the infrastructure profile ensuring consistent parsing |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:00 AM EST.*
