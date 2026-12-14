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

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

The unit file is expected to be deployed via Ansible playbooks from the `~/homelab-iac` repository. Since `ai-master` is the Ansible orchestrator itself, its own service configuration is likely applied through a bootstrap or self-provisioning playbook.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` hosts the IaC repository at `~/homelab-iac`. Key files:

- **`profile_infra.yaml`** — declarative state manifest defining all nodes, their roles, services, and drift expectations
- **`inventory.json`** — live inventory with IP addresses, SSH ports, FQDNs, and hardware specs
- **`ARCHITECTURE.md`** — high-level architecture documentation

The node drives configuration across the fleet by executing playbooks against registered nodes. It reads `profile_infra.yaml` as the authoritative source of intent and compares it against detected reality to compute drift.

### Network Wiring

| Target | Port | Protocol | Purpose |
|---|---|---|---|
| Local | `8090` | HTTP | Raphael web UI |
| Fleet nodes | `${ssh_port}` | SSH | Ansible orchestration |

Outbound SSH connections to all registered nodes use the ports defined in `inventory.json`. Inbound traffic is limited to the Raphael web UI on port `8090` and SSH for administrative access.

### Drift Monitoring

The `profile_infra.yaml` state semantics define three dimensions:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three dimensions align: status is `active` across defined, detected, and future. Drift is `none`. This means the node is operating exactly as intended with no configuration divergence.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer between machines |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `ai-master.home.local`) |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`); drift means something has changed without authorization |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines over SSH without requiring agents on target nodes |
| **Control plane** | The management layer of a system — the node that makes decisions and coordinates work, as opposed to worker nodes that execute tasks |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads |
| **Raphael** | The operator-facing web dashboard for this homelab, served by `raphael-web.service` on port `8090` |
| **Playbook** | An Ansible file containing ordered tasks that automate configuration changes across the fleet |
| **Inventory** | The structured record (`inventory.json`) of all known nodes, their addresses, hardware specs, and connection details |

---
*Curated by Raphael from Git + RAG on 2026-12-14 05:03 PM EST.*
