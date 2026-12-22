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

The node is declared in `profile_infra.yaml` under the `maynard-Z170N-Gaming-5` key. Key configuration values are templated via `${INVENTORY.maynard-Z170N-Gaming-5.*}` references, pulling from `~/homelab-iac/inventory.json`. This includes IP address, SSH port, FQDN, RAM size, OS, init system, and Docker availability.

### Role Assignments

| Category | Roles |
|----------|-------|
| Defined | tier-1-fast-tactician, bare-metal-inference |
| Detected | tier-1-fast-tactician, bare-metal-inference |
| Future | code-scout |

Defined and detected roles match exactly—no drift. The `code-scout` role is planned but excluded from drift calculations per the `state_semantics` rules in `profile_infra.yaml`.

### Service Definition

The node declares one service:

| Property | Value |
|----------|-------|
| Name | llama-server |
| Port | 8080 (templated via inventory) |
| Unit | Templated via inventory |
| State | enabled |
| Detected model | qwen2.5-coder-7b |

The detected state confirms `llama-server` is running on port 8080 with the `qwen2.5-coder-7b` model loaded. The `loaded_models` field records the mapping `:8080 -> qwen2.5-coder-7b`.

### Drift Status

| Field | Value |
|-------|-------|
| Defined status | active |
| Detected status | active |
| Future status | active |
| Drift | none |

Zero drift means the operator's declared intent in `profile_infra.yaml` matches what discovery has observed on the machine. This is the ideal state for all homelab nodes.

## Deployment & Wiring

### Network & Access

The node is reachable at `192.168.1.103` on the homelab LAN. SSH port and FQDN are managed through `inventory.json` and referenced via template variables. The `llama-server` API listens on port **8080**, making it available to other homelab services (such as `raphael-rag` on `agx-orin`) for inference requests.

### Service Management

The `llama-server` service is declared with `state: enabled`, meaning it starts automatically on boot. The systemd unit name is templated via `${INVENTORY.maynard-Z170N-Gaming-5.services.llm.unit}`, keeping the actual unit filename in the inventory file rather than hardcoded in the profile.

### Infrastructure as Code

All node metadata lives in two files within `~/homelab-iac/`:

| File | Purpose |
|------|---------|
| `profile_infra.yaml` | Role, service, and drift declarations |
| `hardware/maynard-z170n-gaming-5.yaml` | Hardware specs (memory, BIOS, board) |

The hardware YAML captures low-level details like DIMM slot population, BIOS version, and board vendor. The profile YAML captures operational intent—roles, services, and status. The `inventory.json` file serves as the single source of truth for variable values (IP, RAM, SSH port, etc.), referenced by both files via `${INVENTORY.*}` templating.

### Comparison with agx-orin

Unlike `agx-orin` (which runs three services: `qdrant`, `raphael-rag`, and `llama-server`), `maynard-Z170N-Gaming-5` runs only `llama-server`. This makes it a focused, single-purpose inference node—lower complexity, lower resource contention, and a clear role boundary within the homelab architecture.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|------|------------|
| **DIMM** | Dual In-line Memory Module—the physical RAM stick that plugs into a motherboard slot. |
| **DDR4** | Fourth-generation Double Data Rate Synchronous Dynamic RAM—the memory standard used on this board. |
| **MT/s** | Mega Transfers per second—measures how many data transfers a memory module completes per second. |
| **BIOS** | Basic Input/Output System—firmware that initializes hardware before the OS boots. |
| **FQDN** | Fully Qualified Domain Name—the complete domain name (e.g., `host.lan`) for a machine on the network. |
| **IaC** | Infrastructure as Code—the practice of managing servers via declarative config files rather than manual setup. |
| **Drift** | The difference between what is declared (intent) and what is actually running (reality). Zero drift = perfect alignment. |
| **Tier-1-fast-tactician** | Homelab role label for a node optimized for fast, low-latency inference—typically smaller models with quick response times. |
| **Bare-metal inference** | Running AI model inference directly on hardware without containerization or virtualization overhead. |
| **Code-scout** | Planned future role for automated code review or scouting workflows (not yet active). |
| **llama-server** | The inference server binary (from llama.cpp) that loads and serves GGUF-format language models via an API. |
| **GGUF** | A model file format optimized for use with llama.cpp-based inference servers. |
| **qwen2.5-coder-7b** | A 7-billion-parameter language model from the Qwen family, fine-tuned for code generation and completion. |
| **x86_64** | The 64-bit processor architecture used by Intel and AMD desktop/server CPUs. |
| **Inventory.json** | The central variable store in `homelab-iac` that holds per-node values (IP, RAM, ports) referenced by templating. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:17 PM EST.*
