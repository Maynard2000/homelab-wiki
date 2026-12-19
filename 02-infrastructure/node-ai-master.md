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

This is the operator-facing Raphael dashboard. No other services are defined, detected, or planned for this node. The service is managed as a systemd unit (`raphael-web.service`) and is in `enabled` state, meaning it starts on boot.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is not an inference node. For comparison:

- `maynard-Z170N-Gaming-5` runs `qwen2.5-coder-7b` on port `8080`
- `agx-orin` runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, bound to port `8090`. It is declared in `profile_infra.yaml` under the node's `services.defined` block with `state: enabled`. The detection layer confirms it is `running`, so no drift exists.

### Ports

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like, and a discovery process populates the `detected` fields to compare against.

### Drift Monitoring

The state semantics in `profile_infra.yaml` define three layers:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three layers agree: `active` status, both roles present, `raphael-web` running. Drift is `none`.

### Playbook & Inventory Wiring

The node is registered in the inventory and referenced by its key `ai-master`. All variable interpolation uses the `${INVENTORY.ai-master.*}` pattern, pulling from `inventory.json`. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing systems via declarative YAML playbooks. |
| **Control plane** | The management layer responsible for orchestrating and coordinating other nodes, as opposed to running workloads directly. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across other machines. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **Raphael** | The operator-facing web dashboard hosted on `ai-master`, serving as the homelab's UI. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to the node. |
| **systemd** | The init system and service manager used on most modern Linux distributions; manages services via unit files. |
| **Unit file** | A systemd configuration file (e.g., `raphael-web.service`) that defines how a service starts, stops, and behaves. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:05 AM EST.*
