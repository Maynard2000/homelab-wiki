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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory with `registered: true`.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard that provides visibility into the homelab's AI stack, model status, and node health. It is managed as a systemd unit (`raphael-web.service`) and is set to `enabled`, meaning it starts automatically on boot.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal — it is a management node, not a workload host.

### State Semantics

The node's status follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, all three states report `active`, and `future` contains no additional roles or services. Drift is **none**, confirming that the node is operating exactly as intended.

## Deployment & Wiring

### Ports & Network

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (management) |

The node exposes port `8090` for the Raphael web dashboard and its configured SSH port for Ansible orchestration and remote management. No inference ports (e.g., `8080` for llama-server) are open on this node.

### Systemd

The sole service unit is `raphael-web.service`. It is:

- **Enabled** — starts on boot via systemd
- **Running** — confirmed by detection
- **Port-bound** — listens on `8090`

No other systemd units are defined or detected for `ai-master`. The node's init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), which in a modern Linux deployment would be systemd.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state document that Ansible playbooks consume to configure and verify each node.

Key orchestration responsibilities:

- **Inventory management** — maintains `inventory.json` with live addresses, specs, and credentials for all nodes
- **Playbook execution** — drives configuration across `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and any future nodes
- **Drift detection** — compares defined intent against detected reality and reports discrepancies

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master; runs inference |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master; runs inference |
| `orin-nano` | registered | Managed by ai-master |
| `pihole` | DNS | Managed by ai-master |

`ai-master` does not appear as a target of inference workloads. It is the **source of truth** for fleet configuration and the **entry point** for the operator via the Raphael web UI on port `8090`.

### Deployment Summary

1. **Provision** the x86_64 machine with the target OS and init system
2. **Register** the node in `inventory.json` with IP, SSH port, FQDN, RAM, and Docker status
3. **Define** the node in `profile_infra.yaml` with roles (`control-plane`, `ansible-orchestrator`) and the `raphael-web` service
4. **Deploy** `raphael-web.service` as a systemd unit bound to port `8090`
5. **Clone** the IaC repo to `~/homelab-iac` and configure Ansible for fleet orchestration
6. **Verify** drift is `none` — defined and detected states match

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation scripts rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.homelab.local`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **systemd** | The init system and service manager used by most modern Linux distributions; controls which services start on boot |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a central control node |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state); drift means something has changed unexpectedly |
| **Control plane** | The management layer of a system — the node or service responsible for coordinating and directing other components |
| **Orchestrator** | A system or node that automates the deployment, coordination, and lifecycle of other systems |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference |
| **RAM** | Random Access Memory — the working memory of a computer; measured in gigabytes (GB) |
|

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:24 PM EST.*
