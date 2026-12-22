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

Defined and detected roles match exactly—no drift. The **tier-1-fast-tactician** designation positions this node as the low-latency, code-focused inference endpoint, complementing the **tier-2-deep-strategist** role on `agx-orin` which handles larger models.

### Service Configuration

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

Detected state confirms `llama-server` is **running** on port 8080, serving the `qwen2.5-coder-7b` model. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—vendor strings, BIOS version, memory slot population, DIMM part numbers—providing the physical inventory layer beneath the logical `profile_infra.yaml` declaration.

### Drift Status

| Field | Defined | Detected | Drift |
|-------|---------|----------|-------|
| Status | active | active | none |
| Roles | 2 defined | 2 detected | none |
| Services | llama-server | llama-server | none |

Zero drift means the node's observed reality matches operator intent perfectly. No remediation is needed.

## Deployment & Wiring

### Network Endpoint

| Parameter | Value |
|-----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | (from inventory) |
| FQDN | (from inventory) |
| Inference Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The inference API is exposed on port 8080, consistent with the homelab-wide convention where `llama-server` instances bind to 8080 regardless of host.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The systemd unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), keeping the unit reference DRY across the infrastructure-as-code repository.

### Inventory Integration

All node-specific values flow from `~/homelab-iac/inventory.json` through template variables. This means:

- **IP, [SSH](/glossary#ssh) port, [FQDN](/glossary#fqdn)** — single source of truth in inventory
- **[RAM](/glossary#ram), OS, init, [Docker](/glossary#docker)** — hardware facts injected at render time
- **Service port and unit** — defined once, referenced in profile

To modify any of these values, update `inventory.json` and re-render the profile. The hardware YAML file serves as a complementary physical inventory record, useful for discovery and validation scripts.

### Comparison with agx-orin

| Aspect | maynard (this node) | agx-orin |
|--------|---------------------|----------|
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Arch | x86_64 | aarch64 |
| Services | 1 (llama-server) | 3 (qdrant, raphael-rag, llama-server) |

The maynard node is intentionally lean—single-purpose inference with no vector database or [RAG](/06-learning/how-rag-works) service co-located. This keeps the resource footprint minimal and inference latency low.

### Future Expansion

The `code-scout` role is listed under `future` roles but excluded from drift calculations per the `state_semantics` rules. When activated, expect a new service definition or model swap on this node. The two empty DIMM slots provide headroom for additional RAM if larger models are considered.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — current mainstream memory standard |
| **MT/s** | Mega Transfers per second — measures memory bandwidth (often loosely called MHz) |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access |
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **Drift** | Mismatch between declared intent (defined) and observed reality (detected) |
| **Tier-1-fast-tactician** | Homelab role: low-latency, code-focused inference node |
| **Tier-2-deep-strategist** | Homelab role: larger-model, deeper-reasoning inference node |
| **Bare-metal inference** | Running AI models directly on hardware without containerization overhead |
| **Code-scout** | Planned future role for automated code review/scouting workflows |
|

---
*Curated by Raphael from Git + RAG on 2026-12-22 06:59 AM EST.*
