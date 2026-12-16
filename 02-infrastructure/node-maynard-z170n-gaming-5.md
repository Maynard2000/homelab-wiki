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

The service is defined with `state: enabled`, meaning it should start on boot. Detection confirms it is actively running and serving the `qwen2.5-coder-7b` model on port 8080.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in perfect alignment—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → `qwen2.5-coder-7b` |

Zero drift means the node's observed state matches operator-authored intent exactly. This is the target state for all homelab nodes.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` |
| SSH port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM service port | 8080 |

All endpoint values are resolved at runtime from `inventory.json`. The LLM service port is hardcoded in detection at **8080**, matching the templated definition.

### Systemd Unit

The `llama-server` service runs as a systemd unit (templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`). The node's init system is declared via `${INVENTORY.maynard-Z170N-Gaming-5.init}`. The unit is set to `enabled`, ensuring it starts automatically on boot without manual intervention.

### IaC Repository Structure

The node's configuration lives across two key files:

- **`profile_infra.yaml`** — Declares the node's identity, roles, services, and drift status. This is the authoritative intent document.
- **`hardware/maynard-z170n-gaming-5.yaml`** — Stores hardware discovery data: board details, BIOS version, memory slot population, and DIMM part numbers.

The `inventory_source` is `~/homelab-iac/inventory.json`, and the `iac_repo` root is `~/homelab-iac`. The inventory snapshot date is **2026-12-03T13:50:21Z**.

### GPU & Accelerator

The node's inference workload runs on an **NVIDIA GeForce GTX 1080 Ti**. This GPU provides the CUDA-accelerated compute needed for `llama-server` to serve the `qwen2.5-coder-7b` model with acceptable latency for the tier-1-fast-tactician role.

### Comparison with Homelab Peers

| Node | Role | GPU | Drift |
|------|------|-----|-------|
| `maynard-Z170N-Gaming-5` (`192.168.1.103`) | tier-1-fast-tactician | GTX 1080 Ti | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) | present |

Unlike `agx-orin` (which shows drift and is currently unreachable), `maynard-Z170N-Gaming-5` is fully operational with zero drift—a clean reference node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **IaC** | **Infrastructure as Code** — Managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | **Large Language Model** — A machine learning model trained on vast text data to generate and complete language. |
| **DIMM** | **Dual In-line Memory Module** — A individual RAM stick that plugs into a motherboard slot. |
| **DDR4** | **Double Data Rate 4** — A generation of RAM technology; faster than DDR3, slower than DDR5. |
| **MT/s** | **Mega Transfers per second** — A measure of memory speed; higher numbers mean faster data transfer. |
| **FQDN** | **Fully Qualified Domain Name** — The complete domain name for a specific machine (e.g., `maynard.local`). |
| **CUDA** | **Compute Unified Device Architecture** — NVIDIA's parallel computing platform and API for GPU-accelerated processing. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state of a node. Zero drift = perfect alignment. |
| **Systemd** | The init system and service manager for most modern Linux distributions; controls which services start on boot. |
| **Bare-metal** | Running software directly on physical hardware without a hypervisor or virtualization layer.

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:17 PM EST.*
