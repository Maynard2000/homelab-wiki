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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines (llama-server, qdrant, raphael-rag) are deployed here; those run on `agx-orin` and `maynard-Z170N-Gaming-5`.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined**: `active` — operator-authored intent.
- **Detected**: `active` — machine-observed reality, refreshed by discovery.
- **Future**: `active` — planned state, excluded from drift calculations.
- **Drift**: `none` — no divergence between defined and detected.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet members. The `profile_infra.yaml` file serves as the declarative state manifest, with `schema_version: '1.0'` and the latest inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH access uses the port defined in inventory. No other ports are declared in `profile_infra.yaml` for this node.

### Systemd Units

The single managed unit is `raphael-web.service`, set to `enabled` (starts on boot) and confirmed `running` by discovery. No other systemd units are declared for `ai-master` in the infrastructure profile.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the tiered inference architecture:

| Node | Tier | Role |
|---|---|---|
| `ai-master` | — | control-plane, orchestrator |
| `maynard-Z170N-Gaming-5` | tier-1 | fast-tactician, bare-metal inference |
| `agx-orin` | tier-2 | deep-strategist, edge-ai-worker |

The architecture document (`ARCHITECTURE.md`) references `ai-master` as part of the directory structure (`DIR-008`), with live addresses and specs resolving dynamically from `inventory.json` and `profile_infra.yaml`.

### Drift Monitoring

Because drift is `none`, no reconciliation playbooks are needed for this node. The discovery process confirms that both roles (`control-plane`, `ansible-orchestrator`) and the single service (`raphael-web` on port `8090`) match between defined intent and detected reality. The `future` arrays for roles, services, and status are all empty or aligned, indicating no pending changes are queued.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a host (e.g., `ai-master.home.local`). |
| **Drift** | Divergence between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **Systemd** | The init system and service manager for most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses SSH to configure and manage remote machines from a central control node. |
| **Control plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to the data plane, which handles actual workloads. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |
| **Inventory** | The `inventory.json` file that stores live connection details (IP, SSH port, FQDN, hardware specs) for every node in the fleet. |
| **Playbook** | An Ansible file containing a list of tasks and roles to execute on target nodes. |
| **Tier-1 / Tier-2** | The homelab's inference hierarchy: tier-1 nodes handle fast, low-latency tasks; tier-2 nodes handle deeper, more complex reasoning workloads. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 07:03 PM EST.*
