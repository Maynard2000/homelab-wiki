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

The service is defined with `state: enabled`, ensuring it starts on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

The node reports **zero drift**:

- **Defined status:** active
- **Detected status:** active
- **Future status:** active
- **Drift:** none

This means the operator's intent (defined) matches the machine-observed reality (detected) exactly. The discovery process has confirmed both roles and the running service state.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | Templated via inventory |
| FQDN | Templated via inventory |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port 8080, following the same convention used across the homelab (e.g., `agx-orin` also serves `llama-server` on 8080).

### Systemd Service

The `llama-server` runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The unit is set to `enabled`, meaning it will start automatically at boot. The init system is templated via `${INVENTORY.maynard-Z170N-Gaming-5.init}`, confirming systemd as the process manager.

### IaC Repository Structure

The node's configuration lives across two key files in `~/homelab-iac`:

1. **`profile_infra.yaml`** — Declares the node's endpoint, hardware specs, roles, services, and drift status. This is the authoritative intent document.
2. **`hardware/maynard-z170n-gaming-5.yaml`** — Stores detailed hardware discovery data including memory slot population, BIOS version, and board vendor information.

The `inventory.json` file provides the templated values (IP, SSH port, RAM, OS, Docker status) that `profile_infra.yaml` references. This separation keeps hardware discovery data distinct from operator-defined intent.

### Model Serving

The node currently serves a single model:

| Model | Port | Status |
|-------|------|--------|
| `qwen2.5-coder-7b` | 8080 | Running |

The `qwen2.5-coder-7b` model is a 7-billion parameter code-focused language model, well-suited to the GTX 1080 Ti's 11 GB VRAM. This aligns with the node's tier-1-fast-tactician role—prioritizing speed and responsiveness for code completion tasks over deep reasoning (which is handled by the tier-2-deep-strategist on `agx-orin`).

### Future Expansion

Two DIMM slots remain empty, offering up to 48 GB of additional RAM. The planned `code-scout` role may require additional resources or a different model, but no future services are currently defined (`future: []` in the services block).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **BIOS** | Basic Input/Output System — firmware that initializes hardware at boot before the OS loads. |
| **DDR4** | Double Data Rate 4 — a type of RAM (memory) standard; faster than older DDR3. |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick that plugs into the motherboard. |
| **Drift** | The gap between what the operator *defined* (intent) and what the machine *detected* (reality). Zero drift = perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a device (e.g., `maynard.homelab.local`). |
| **IaC** | Infrastructure as Code — managing servers and networks through config files instead of manual setup. |
| **LLM** | Large Language Model — an AI model that generates text, code, or answers (e.g., Qwen, Llama). |
| **MT/s** | Mega Transfers per second — a measure of memory speed; higher = faster data access. |
| **RAM** | Random Access Memory — the working memory a computer uses to run tasks. |
| **SSH** | Secure Shell — a protocol for remotely logging into and controlling a computer over a network. |
| **Systemd** | The default service/process manager on most Linux systems; handles starting, stopping, and monitoring services. |
| **Tier-1-fast-tactician** | A homelab role designation meaning "quick, lightweight AI responses" — optimized for speed

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:27 AM EST.*
