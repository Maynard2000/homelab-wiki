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

All endpoint values resolve at runtime from `inventory.json`. The IaC repo lives at `~/homelab-iac`, and the inventory snapshot is dated `2026-12-03T13:50:21Z`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard. No other services are defined, detected, or planned. The `future` list is empty, confirming no additional workloads are scheduled for this node.

### Model Workloads

`loaded_models: []` — this node hosts zero models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository (`~/homelab-iac`) contains `profile_infra.yaml` as the authoritative state definition. Playbooks read this file to determine desired state for every registered node, then push configuration via SSH to each endpoint.

The state semantics follow a three-column model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### Service Management

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) on port `8090`. It is set to `enabled` (starts on boot) and confirmed `running` by discovery. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), which for a standard x86_64 Linux deployment is expected to be systemd.

### Network Wiring

| Direction | Protocol | Port | Purpose |
|---|---|---|---|
| Inbound | SSH | `${INVENTORY.ai-master.ssh_port}` | Ansible & admin access |
| Inbound | HTTP | `8090` | Raphael web UI |
| Outbound | SSH | varies | Playbook dispatch to fleet |

`ai-master` initiates outbound SSH connections to all other registered nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, etc.) to execute configuration management. Inbound traffic is limited to SSH for orchestration and port `8090` for the dashboard.

### Playbook & Inventory Flow

1. Operator edits `profile_infra.yaml` to declare desired state
2. Ansible reads `inventory.json` for live addresses and credentials
3. Playbooks execute against each node's [SSH](/glossary#ssh) endpoint
4. Discovery refreshes `detected` state post-run
5. Drift is recalculated; clean runs maintain `drift: none`

The architecture reference (`ARCHITECTURE.md`) confirms that live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`, keeping the IaC repo portable across environment changes.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.lan`) |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`); zero drift means the system matches its blueprint |
| **systemd** | The default init system and service manager on modern Linux distributions; manages unit files that define how services start, stop, and restart |
| **Unit** | A systemd unit file — a configuration document that tells systemd how to manage a specific service, mount, or timer |
| **Ansible** | An agentless automation tool that uses SSH to configure remote machines from a central control node |
| **Playbook** | An Ansible script (written in YAML) that describes a sequence of configuration tasks to execute against target nodes |
| **Inventory** | A JSON or YAML file listing all managed nodes with their addresses, credentials, and metadata |
| **Control plane** | The node responsible for orchestration and decision-making, as opposed to running workloads |
| **Orchestrator** | The role that coordinates configuration, deployment, and lifecycle management across multiple machines |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs |
| **Raphael** | The operator-facing web dashboard hosted on `ai-master` at port 8090, providing homelab visibility |
| **Schema version** | A version tag (`1.0`) in `profile_infra.yaml` ensuring parsers interpret the file structure correctly |

---
*Curated by Raphael from Git + RAG on 2026-12-25 07:17 PM EST.*
