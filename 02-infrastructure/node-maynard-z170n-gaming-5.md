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

The board has 4 [DIMM](/glossary#dimm) slots with a maximum capacity of 64 GB. Currently populated with 16 GB across two channels:

| Slot | Size | Type | Speed |
|------|------|------|-------|
| ChannelA-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelA-DIMM1 | Empty | — | — |
| ChannelB-DIMM0 | 8 GB | DDR4 | 2133 MT/s |
| ChannelB-DIMM1 | Empty | — | — |

Modules are G.Skill F4-3200C16-8GTZ (rated for 3200 [MT/s](/glossary#mt-s) but running at 2133 MT/s due to platform limitations). Two slots remain available for future expansion.

## Configuration & Components

### Infrastructure Definition

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM, OS, init system, and Docker status.

### Service Definition

| Property | Value |
|----------|-------|
| Service name | `llama-server` |
| Port | 8080 |
| Unit | `${INVENTORY...services.llm.unit}` |
| State (defined) | enabled |
| State (detected) | running |
| Model loaded | `qwen2.5-coder-7b` |

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080. The loaded model mapping is recorded as `:8080 -> qwen2.5-coder-7b`.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match perfectly—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Status (defined) | active |
| Status (detected) | active |
| Drift | none |

[Zero drift](/glossary#zero-drift) means the operator's declared intent and the machine's observed reality are fully aligned. No remediation is needed.

## Deployment & Wiring

### Network & Access

| Endpoint | Value |
|----------|-------|
| IP Address | `192.168.1.103` |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. SSH access and FQDN are resolved at runtime from the inventory file. The `llama-server` API is exposed on port 8080 for inference requests.

### Systemd Integration

The service unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), which resolves to the actual systemd unit file on the host. With `state: enabled`, the unit is configured to start automatically at boot via systemd. The init system for this node is declared in inventory under `${INVENTORY.maynard-Z170N-Gaming-5.init}`.

### IaC Repository Structure

The node's configuration lives in two key files within `~/homelab-iac`:

- **`profile_infra.yaml`** — Declares the node's roles, services, hardware specs, and drift status. Uses `${INVENTORY.*}` templating for environment-specific values.
- **`hardware/maynard-z170n-gaming-5.yaml`** — Stores low-level hardware discovery data: DIMM slot details, BIOS version, board vendor, and memory speeds.

The inventory snapshot date is `2026-12-03T13:50:21Z`, and the schema version is `1.0`.

### Comparison with agx-orin

For context, the homelab's other inference node `agx-orin` runs a significantly larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) and hosts additional services (qdrant on 6333, raphael-rag on 8002). The `maynard` node is purpose-built for fast, lightweight code-focused inference on a single GPU, making it the latency-optimized complement to the AGX Orin's deeper reasoning workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `maynard.local`) |
| **DIMM** | Dual In-line Memory Module — a physical RAM stick inserted into a motherboard slot |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the standard RAM type for this platform |
| **MT/s** | Mega Transfers per second — measures memory data rate |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots |
| **systemd** | The init system and service manager on most modern Linux distributions |
| **drift** | The difference between declared intent (defined) and observed reality (detected) |
| **bare-metal** | Running directly on physical hardware, not inside a VM or container |
| **tier-1-fast-tactician** | Homelab role label for a low-latency, quick-response inference node |
| **code-scout** | Planned future role for automated code review/scouting workflows |
| **GPU** | Graphics Processing Unit — used here for accelerated model inference |
| **x86_64** | 64-bit processor architecture standard for Intel/AMD desktop CPUs |
| **schema_version** | Version tag for the `profile_infra.yaml` format, ensuring tooling compatibility |
| **inventory.json** | The source-of-truth file providing runtime values (IP, RAM, OS) to templated configs |

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:18 AM EST.*
