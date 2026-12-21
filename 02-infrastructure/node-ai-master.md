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

[Drift](/glossary#drift) status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH for Ansible playbook execution and serves the Raphael web UI on a dedicated port.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the primary UI through which the homelab owner interacts with the fleet. It is managed as a systemd unit (`raphael-web.service`) and is set to `enabled`, meaning it starts automatically on boot.

No other services are defined, detected, or planned for this node. This is intentional: `ai-master` is a lean control plane, not a service host.

### Status & Drift

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web | raphael-web | none |
| Loaded models | — | — | none |

Drift is **none** across all dimensions. The operator's intent in `profile_infra.yaml` matches machine-observed reality exactly. No future roles or services are planned.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and others) via SSH.

The `profile_infra.yaml` file serves as the authoritative state manifest. It uses a `defined` / `detected` / `future` state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Systemd

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running by discovery. No other systemd units are declared for this node.

### Network Wiring

| Destination | Port | Protocol | Purpose |
|---|---|---|---|
| Local (operator) | `8090` | HTTP | Raphael web UI |
| Fleet nodes | `22` (SSH) | SSH | Ansible playbook execution |

`ai-master` initiates outbound SSH connections to all managed nodes. Inbound traffic is limited to the Raphael web UI on port `8090`.

### Inventory Snapshot

The current inventory snapshot is dated `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot at playbook runtime.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files instead of manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain (e.g., `ai-master.homelab.local`) |
| **Drift** | The gap between what you *intended* a system to look like (defined) and what it *actually* looks like (detected) |
| **Systemd** | The init system and service manager on most modern Linux distros; manages which programs start at boot and stay running |
| **Ansible** | An automation tool that uses SSH to configure multiple machines from a central control node using YAML playbooks |
| **Control plane** | The management layer that orchestrates and configures other machines, as opposed to doing the actual work itself |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, used here for AI model inference |
| **RAM** | Random Access Memory — the working memory of a computer; measured in gigabytes (GB) |
| **Docker** | A platform for running applications in isolated containers; listed as a capability but no containers are declared on this node |
| **Playbook** | An Ansible YAML file describing a sequence of configuration tasks to run on target machines |
| **Inventory** | The list of all managed nodes and their connection details (IP, SSH port, credentials) |

---
*Curated by Raphael from Git + RAG on 2026-12-21 05:01 PM EST.*
