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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing web dashboard for the Raphael system. No other services are defined, detected, or planned for this node.

### Loaded Models

**None.** The `loaded_models` list is explicitly empty. This is by design — `ai-master` is the orchestration brain, not a compute worker.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node push configuration to all registered fleet members. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), records what discovery finds (detected), and tracks planned changes (future).

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — the node is exactly where the operator intends it to be.

### Service Management

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) on port `8090`. It is set to `enabled` (starts on boot) and confirmed `running` by discovery. No additional systemd units, Docker containers, or cron jobs are declared for this node.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in inference routing, model serving, or vector database operations. Those responsibilities belong to:

- **`agx-orin`** — tier-2 deep strategist, edge AI worker (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — tier-1 fast tactician, bare-metal inference (active, serving `qwen2.5-coder-7b`)

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **Drift** | The difference between defined intent and detected reality; drift means something changed without authorization |
| **Orchestrator** | The node that issues commands and playbooks to other machines, rather than running workloads itself |
| **Control Plane** | The management layer that configures and monitors other nodes, as opposed to the data plane that handles actual work |
| **Systemd Unit** | A service definition file managed by systemd, Linux's init system; `.service` units control daemons |
| **Playbook** | An Ansible file containing a list of tasks to execute on remote nodes |
| **Inventory** | The JSON file listing all known hosts, their addresses, and hardware specs |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **Raphael** | The homelab's AI assistant system; `raphael-web` is its browser-based dashboard |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:51 AM EST.*
