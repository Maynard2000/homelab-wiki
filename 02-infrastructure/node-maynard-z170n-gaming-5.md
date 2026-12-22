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

Defined and detected roles match exactly—no drift. The **future** role `code-scout` is excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |

Detected state confirms `llama-server` is **running** on port `8080`, serving model `qwen2.5-coder-7b`. The loaded model mapping is `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined | active |
| Detected | active |
| Future | active |
| Drift | **none** |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery pipeline has confirmed alignment across roles, services, and overall node status.

## Deployment & Wiring

### Network & Access

The node is reachable at `192.168.1.103` on the homelab LAN. SSH port and FQDN are managed through `inventory.json` and templated into the infrastructure profile. The `llama-server` API listens on port **8080**, making it available to other homelab nodes (such as `agx-orin`) for inference requests.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the unit reference consistent with the inventory source of truth.

### Infrastructure as Code Flow

1. **Inventory** (`~/homelab-iac/inventory.json`) — stores raw node facts: IP, SSH port, RAM, OS, Docker availability, service ports.
2. **Hardware YAML** (`~/homelab-iac/hardware/maynard-z170n-gaming-5.yaml`) — captures low-level hardware discovery: DIMM layout, BIOS version, board vendor, memory speeds.
3. **Profile** (`~/homelab-iac/profile_infra.yaml`) — the authoritative intent document. References inventory via `${INVENTORY.*}` templates. Defines roles, services, and expected state.
4. **Discovery** — a separate pipeline refreshes `detected` fields by probing the live node. Results are compared against `defined` to calculate drift.

### Comparison with agx-orin

| Aspect | maynard | agx-orin |
|--------|---------|----------|
| Role | tier-1-fast-tactician | tier-2-deep-strategist |
| Model | qwen2.5-coder-7b | Qwen4-35B-A3B |
| GPU | GTX 1080 Ti | Orin (nvgpu) |
| Services | llama-server | llama-server, qdrant, raphael-rag |
| Arch | x86_64 | aarch64 |

The maynard node is purpose-built for fast, lightweight code inference. The agx-orin handles heavier strategic workloads with a larger model and additional services (vector DB, [RAG](/06-learning/how-rag-works) pipeline).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical form factor of RAM sticks that plug into a motherboard. |
| **DDR4** | Fourth-generation Double Data Rate SDRAM — the current mainstream RAM standard for desktop platforms. |
| **MT/s** | Mega Transfers per second — measures how many data transfers a memory module completes per second. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `maynard.homelab.local`) that resolves to a specific network host. |
| **IaC** | Infrastructure as Code — the practice of declaring and managing infrastructure through machine-readable config files rather than manual setup. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | A homelab role designation for a node optimized for low-latency, quick-response inference tasks. |
| **Bare-metal inference** | Running AI model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | A planned future role for automated code review or scouting workflows (not yet active). |
| **llama-server** | The inference server binary (from the llama.cpp project) that serves GGUF-format language models via an HTTP API. |
| **GGUF** | A model file format optimized for use with llama.cpp-based inference engines. |
| **Systemd unit** | A service definition file managed by systemd, the init system on most modern Linux distributions. |
| **Inventory** | The central JSON file (`inventory.json`) that stores per-node facts used as the single source of truth for templating. |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:03 PM EST.*
