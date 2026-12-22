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

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node runs one service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The unit name and port are templated from `inventory.json` (`services.llm.port`, `services.llm.unit`), keeping the profile DRY and environment-agnostic.

### Status & Drift

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → qwen2.5-coder-7b |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process refreshes the `detected` block; the `defined` block remains operator-authored and authoritative.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, full DIMM slot inventory with manufacturer codes and part numbers—providing a hardware ground truth separate from the role/service declarations in `profile_infra.yaml`.

## Deployment & Wiring

### Network Endpoint

| Parameter | Source |
|-----------|--------|
| IP address | `inventory.json` → `.ip` |
| SSH port | `inventory.json` → `.ssh_port` |
| FQDN | `inventory.json` → `.fqdn` |

All endpoint values are templated, meaning the actual IP (`192.168.1.103`), SSH port, and FQDN live in `inventory.json` and are injected at render time. This allows the same profile to work across environments without editing the YAML directly.

### Service Wiring

The `llama-server` service is defined as **enabled**, meaning it starts on boot via its systemd unit. The unit name is templated from inventory, but the detected state confirms it is actively running and bound to port 8080. The model `qwen2.5-coder-7b` is loaded and serving inference requests.

### Comparison with Cluster Peers

For context within the homelab, `agx-orin` also runs `llama-server` on port 8080 but serves a larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) and additionally hosts `qdrant` (port 6333) and `raphael-rag` (port 8002). The maynard node is purpose-built for fast, lightweight code inference—no vector database, no RAG pipeline—keeping its attack surface and resource footprint minimal.

### Drift Monitoring

The homelab's state semantics define three layers:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` vs. `detected`. For maynard, both show `active` status with matching roles and services, yielding `drift: none`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — current mainstream memory standard. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth speed (one transfer per clock cycle). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `maynard.homelab.local`). |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its spec. |
| **Tier-1-fast-tactician** | Homelab role designation for a low-latency, quick-response inference node handling time-sensitive tasks. |
| **Bare-metal inference** | Running ML models directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or code-quality scouting workflows. |
| **llama-server** | The inference server binary (from llama.cpp) that loads GGUF models and exposes an OpenAI-compatible API. |
| **GGUF** | A model file format optimized for llama.cpp inference — quantized, self-contained, and CPU/GPU hybrid-friendly. |
| **IaC** | Infrastructure as Code — managing system configuration through declarative, version-controlled files rather than manual setup. |
| **Systemd unit** | A service definition file managed by systemd, the init system on most Linux distributions. |
| **RAG** | Retrieval-Augmented Generation — a pattern combining vector search with LLM inference for knowledge-grounded responses.

---
*Curated by Raphael from Git + RAG on 2026-12-22 12:57 PM EST.*
