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

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The **tier-1-fast-tactician** designation reflects this node's role as the low-latency, code-focused inference endpoint in the homelab's multi-tier model architecture. The **bare-metal-inference** role confirms it runs inference workloads directly on hardware without containerization overhead.

### Service Definition

The node runs one defined service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | (from inventory) | enabled |

Detected state confirms `llama-server` is **running** on port **8080**, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process has confirmed all services are running as expected.

### Hardware Detail File

A dedicated hardware YAML exists at `homelab-iac/hardware/maynard-z170n-gaming-5.yaml`. This file captures low-level system facts—board vendor, BIOS version, memory slot population, DIMM part numbers—separate from the role/service definitions in `profile_infra.yaml`. This separation keeps hardware discovery data distinct from operator-authored intent.

## Deployment & Wiring

### Network Endpoint

| Property | Value |
|----------|-------|
| IP Address | 192.168.1.103 |
| SSH Port | (from inventory.json) |
| FQDN | (from inventory.json) |
| LLM API Port | 8080 |

The node is reachable on the local network at `192.168.1.103`. The `llama-server` API is exposed on port **8080**, making it accessible to other homelab services and clients for code generation requests.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The systemd unit name is templated from inventory (`${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`), keeping the unit reference centralized. The detected state confirms the service is actively running.

### Model Loading

The node currently loads a single model:

- **qwen2.5-coder-7b** — a 7-billion parameter Qwen model fine-tuned for code tasks, served via `llama-server` on port 8080.

This is a lightweight model choice appropriate for the GTX 1080 Ti's 11 GB [VRAM](/glossary#vram), prioritizing fast inference latency over model depth.

### Inventory Templating

All node-specific values flow from `~/homelab-iac/inventory.json` through template variables. The `profile_infra.yaml` file references:

- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` — network address
- `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` — SSH access
- `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` — fully qualified domain name
- `${INVENTORY.maynard-Z170N-Gaming-5.ram_gb}` — total RAM
- `${INVENTORY.maynard-Z170N-Gaming-5.os}` — operating system
- `${INVENTORY.maynard-Z170N-Gaming-5.init}` — init system
- `${INVENTORY.maynard-Z170N-Gaming-5.docker}` — Docker availability
- `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` — LLM service port
- `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` — systemd unit name

This pattern means the node's identity is fully parameterized—changing an IP or port requires only an update to `inventory.json`, not edits across multiple YAML files.

### State Semantics

The homelab uses a three-state model for all declarations:

- **Defined** — operator-authored intent; authoritative source of truth.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `maynard-Z170N-Gaming-5`, defined and detected states are in full alignment. The `future` array for services is empty, indicating no planned service additions beyond the role-level `code-scout` designation.

### Comparison with Homelab Peers

| Node | Role | Model | Port |
|------|------|-------|------|
| maynard-Z170N-Gaming-5 | tier-1-fast-tactician | qwen2.5-coder-7b | 8080 |
| agx-orin | tier-2-deep-strategist | Qwen4-35B-A3B | 8080 |

Both nodes serve `llama-server` on port 8080 but with different models and roles. The tier-1 node prioritizes speed for code tasks; the tier-2 node on the Jetson AGX Orin

---
*Curated by Raphael from Git + RAG on 2026-12-21 01:07 PM EST.*
