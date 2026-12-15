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

All endpoint values are resolved at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with zero drift.

No other services are defined, detected, or planned for this node. Its `future` arrays are empty across roles, services, and status.

### State Semantics

The node's status follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** (`active`): Operator-authored intent — authoritative.
- **Detected** (`active`): Machine-observed reality — refreshed by discovery.
- **Future** (`active`): Planned state — excluded from drift calculations.

All three states agree. Drift is `none`.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible orchestrator node. It hosts the `homelab-iac` repository at `~/homelab-iac` and reads `inventory.json` as its inventory source. Playbooks authored on this node drive configuration across the entire fleet — it is the single point of control for infrastructure-as-code operations.

The `profile_infra.yaml` file (schema version `1.0`) is the declarative source of truth for node roles, services, and hardware specs. The latest inventory snapshot is dated `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Management access |

Port `8090` is the only application-level port. SSH access is managed via the standard inventory-resolved port.

### Systemd Unit

The `raphael-web.service` unit is the sole systemd-managed service on this node. It is configured as `enabled` (starts on boot) and confirmed `running` by discovery. No other units are defined or detected.

### Fleet Position

`ai-master` sits at the top of the homelab hierarchy as the management brain. It does not participate in inference, storage, or edge workloads. Its clean drift-free state and minimal service footprint make it a stable, low-maintenance anchor for the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool used to configure and manage systems via declarative YAML playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to running workloads itself. |
| **Drift** | A mismatch between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | In Ansible, a structured list of managed nodes and their connection details. Here, `inventory.json` is the source of truth. |
| **Orchestrator** | A system or node that coordinates and automates tasks across multiple other machines. |
| **Raphael** | The homelab's custom web UI and knowledge system, hosted on `ai-master` at port `8090`. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Manages service lifecycle (start, stop, enable). |
| **TLA** | Three-Letter Acronym — a short abbreviation formed from the initial letters of a phrase (e.g., GPU, IaC). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 02:38 AM EST.*
