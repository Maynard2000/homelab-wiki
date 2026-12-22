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

### Role Assignment

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles are in full alignment—no drift. The **code-scout** role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node runs one declared service:

| Service | Port | Unit | State |
|---------|------|------|-------|
| llama-server | 8080 | Templated via inventory | enabled |

The detected state confirms `llama-server` is **running** on port 8080, serving model `qwen2.5-coder-7b`. The port and unit name are templated through `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.port}` and `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}` respectively, allowing centralized management from `inventory.json`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Drift | none |
| Loaded models | `:8080` → qwen2.5-coder-7b |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality exactly. The discovery process confirms the node is healthy and behaving as designed.

## Deployment & Wiring

### Network & Endpoint

| Parameter | Source |
|-----------|--------|
| IP Address | `${INVENTORY.maynard-Z170N-Gaming-5.ip}` → 192.168.1.103 |
| SSH Port | `${INVENTORY.maynard-Z170N-Gaming-5.ssh_port}` |
| FQDN | `${INVENTORY.maynard-Z170N-Gaming-5.fqdn}` |
| LLM API Port | 8080 (detected) |

All endpoint values are resolved at runtime from `inventory.json`, keeping the infrastructure profile portable across environments.

### Systemd Service

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The unit file name is templated via inventory, following the homelab convention of `llama-server.service`. The service binds to port 8080 and exposes an OpenAI-compatible API endpoint for inference requests.

### Model Loading

The node currently loads a single model:

- **qwen2.5-coder-7b** — a 7-billion parameter code-specialized language model from the Qwen family, optimized for code generation and completion. This aligns with the node's tier-1-fast-tactician role, prioritizing low-latency responses for development workflows.

### IaC Repository Structure

The node's configuration lives across two files in `~/homelab-iac`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Role, service, and drift declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware inventory (memory, BIOS, board) |
| `inventory.json` | Runtime-resolved values (IP, ports, RAM, OS) |

The hardware YAML captures low-level details like DIMM slot population, BIOS version, and board vendor—useful for physical maintenance and upgrade planning. The `profile_infra.yaml` file is the authoritative source for operational intent, while `inventory.json` provides the actual runtime values that resolve the template variables.

### Comparison with agx-orin

For context, the homelab's other inference node `agx-orin` runs a larger model (`Qwen4-35B-A3B-UD-IQ4_XS`) on ARM architecture with additional services (qdrant, raphael-rag). The maynard node is purpose-built for fast, code-focused inference on x86_64 with a dedicated GPU, making it the low-latency tier of the two-node inference strategy.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module — the physical RAM stick form factor used in desktop/server motherboards. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM — the memory standard used on this board. |
| **MT/s** | Mega Transfers per second — measures memory bandwidth; higher is faster. |
| **BIOS** | Basic Input/Output System — firmware that initializes hardware before the OS boots. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this node on the network. |
| **IaC** | Infrastructure as Code — managing server configuration through declarative, version-controlled files rather than manual setup. |
| **Drift** | The difference between declared intent (defined state) and observed reality (detected state). Zero drift means perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role designation for a node prioritizing low-latency, quick-response inference—typically for code completion and short-form generation. |
| **Bare-metal inference** | Running AI models directly on physical hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or scouting workflows (not yet active). |
| **llama-server** | A lightweight HTTP server that hosts GGUF-format language models and exposes an

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:40 PM EST.*
