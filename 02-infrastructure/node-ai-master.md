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
| Registered | `true` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in the profile and confirmed `running` in detection. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is empty. This is by design — `ai-master` is an orchestration node, not an inference node.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### State Semantics

The homelab uses a three-state model that applies to `ai-master` as it does to all nodes:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, all three states align: defined is `active`, detected is `active`, future is `active`. Drift is `none`.

### Service Wiring

The `raphael-web.service` systemd unit binds to port `8090`. It is the only service on this node. As the control plane, `ai-master` communicates with other nodes via SSH on the ports defined in `inventory.json` for each target.

### Fleet Context

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1 inference | none |
| `agx-orin` | tier-2 edge AI | present |

`ai-master` is the only node with zero drift and zero loaded models — it is the stable anchor of the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) that uniquely identifies a node on the network. |
| **SSH** | Secure Shell — the encrypted protocol used for remote command execution and file transfer between nodes. |
| **systemd** | The init system and service manager on modern Linux; `.service` units define how daemons start, stop, and restart. |
| **Drift** | The divergence between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **Control plane** | The management layer of a system — the node or set of services responsible for orchestrating, configuring, and monitoring other nodes, as opposed to running primary workloads. |
| **Ansible orchestrator** | The node from which Ansible playbooks are executed to configure and manage the rest of the fleet. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090` from `ai-master`. |
| **`profile_infra.yaml`** | The authoritative state manifest for the homelab, declaring each node's hardware, roles, services, and drift status. Schema version `1.0`. |
| **`inventory.json`** | The machine-readable inventory of all nodes, providing live values (IPs, RAM, OS) that `profile_infra.yaml` interpolates via `${INVENTORY.*}` variables. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs — as opposed to ARM-based architectures like `aarch64`. |
| **GPU / accelerator** | A graphics processing unit used for parallel computation. `ai-master` has none; inference nodes like `agx-orin` and `maynard-Z170N-Gaming-5` rely on them for model serving. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:47 PM EST.*
