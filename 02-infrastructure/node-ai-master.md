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

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable, with drift confirmed as `none`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The Raphael web UI is the operator's primary interface to the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state — no drift.

### Loaded Models

```
loaded_models: []
```

This node hosts zero models. It is not an inference target.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, using a three-state semantics model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Service Management

The `raphael-web.service` is managed via systemd (or the node's configured init system). It listens on port `8090` and is set to `enabled` at boot. No additional systemd units, timers, or cron jobs are declared for this node in the canonical files.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the tiered inference architecture:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

The node is registered (`registered: true`) and fully operational. Its inventory snapshot date is `2026-12-03T13:50:21Z`.

### Drift Status

All three dimensions report zero drift:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

This node is the most stable in the fleet — no configuration divergence between intent and reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool used to configure and manage systems by running declarative "playbooks" over SSH. |
| **Control plane** | The management layer responsible for orchestrating, deploying, and monitoring other nodes — as opposed to doing the actual compute work. |
| **Drift** | The difference between what the operator *intended* (defined state) and what the machine is *actually doing* (detected state). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable config files rather than manual setup. |
| **Init system** | The process manager that starts services at boot (e.g., systemd, SysVinit). |
| **Inventory** | In Ansible, a structured list of managed nodes and their connection details. Here, `inventory.json` holds live addresses and specs. |
| **Orchestrator** | The node or tool that coordinates actions across multiple machines — in this case, `ai-master` driving the fleet via Ansible. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **Raphael** | The homelab's operator-facing web UI and knowledge system, hosted on `ai-master` at port 8090. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and Ansible communication. |
| **systemd** | The default init system and service manager on most modern Linux distributions. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation like GPU, RAM, or IaC. |
| **profile_infra.yaml** | The canonical YAML file that declares each node's hardware, roles, services, and drift status for the homelab. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 08:07 PM EST.*
