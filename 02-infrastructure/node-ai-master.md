# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the fleet. Its primary responsibilities are issuing playbooks, managing inventory state, and hosting the Raphael web UI for the operator-facing dashboard.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty — its role is orchestration, not computation. All inference work is offloaded to the GPU-equipped nodes.

### Role Summary

| Role | Status | Notes |
|---|---|---|
| `control-plane` | defined & detected | Active |
| `ansible-orchestrator` | defined & detected | Active |
| future roles | none | No planned additions |

Drift status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

## Configuration & Components

### Hardware Profile

| Spec | Value |
|---|---|
| Architecture | `x86_64` |
| Accelerator | none |
| RAM | `${INVENTORY.ai-master.ram_gb}` |
| OS | `${INVENTORY.ai-master.os}` |
| Init system | `${INVENTORY.ai-master.init}` |
| Docker | `${INVENTORY.ai-master.docker}` |

Hardware model, RAM, OS, init system, and Docker availability are dynamically resolved from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Endpoint

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, which is intentional: `ai-master` is a management host, not a workload host. No inference engines, vector databases, or RAG services run here. Those are distributed to the edge and inference nodes.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality, refreshed by discovery.
- **Future** (`active`): Planned state, excluded from drift calculations.

Because defined and detected both read `active`, drift is **none**. No remediation is needed.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory snapshot is dated `2026-12-03T13:50:21Z`. Playbooks authored on this node target all registered fleet members. The `profile_infra.yaml` file serves as the single source of truth for node profiles, roles, services, and drift tracking.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-facing port. SSH access is managed via the standard port defined in inventory.

### Systemd Unit

The `raphael-web.service` unit is defined as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running`. No additional systemd units are defined or detected on this node.

### Fleet Position

`ai-master` sits at the top of the orchestration hierarchy:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

It does not participate in inference. It issues commands, tracks state, and serves the dashboard.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to running workloads itself. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | A JSON file (`inventory.json`) containing live addresses, specs, and connection details for all fleet nodes. |
| **Orchestrator** | The node or process that coordinates deployment and configuration across multiple machines. |
| **RAG** | Retrieval-Augmented Generation — a technique combining a language model with a vector database to ground responses in retrieved documents. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files for services. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three capital letters (e.g., GPU, SSH). |
| **Unit** | In systemd, a unit is a single manageable component (service, mount, timer) defined by a `.service`, `.mount`, or similar file. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:54 PM EST.*
