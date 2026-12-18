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

`ai-master` runs a single service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** for the entire fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered hosts.

The `profile_infra.yaml` file (schema version `1.0`) serves as the single source of truth for node intent. It uses a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory.

### Systemd

The `raphael-web.service` unit is the sole systemd-managed service on this node. It is set to `enabled` (starts on boot) and confirmed `running` at discovery time.

### Playbook & Inventory Wiring

The node participates in the homelab IaC pipeline as follows:

1. **Inventory resolution** — `inventory.json` provides live addresses, specs, and credentials.
2. **Profile declaration** — `profile_infra.yaml` declares roles, services, and expected state.
3. **Discovery refresh** — automated discovery populates `detected` fields.
4. **Drift check** — CI or manual runs compare `defined` vs `detected`.

Since `ai-master` is the orchestrator itself, it is the node from which playbooks are issued. It does not need to be provisioned by another node — it is the provisioning origin.

### Fleet Context

`ai-master` sits at the top of the management hierarchy. The fleet it orchestrates includes:

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1 inference | none |
| `agx-orin` | tier-2 edge worker | present |
| `orin-nano` | registered | — |
| `pihole` | DNS | — |

The `agx-orin` node currently shows drift (`defined: active`, `detected: unreachable`), making `ai-master` the critical node for remediation playbooks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **Orchestrator** | The node or tool that initiates and coordinates configuration changes across multiple machines. |
| **Control plane** | The management layer responsible for directing other nodes, as opposed to the data plane which handles actual workloads. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd-managed service definition file (e.g., `raphael-web.service`) that declares how a process should run. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target hosts. |
| **Inventory** | The structured list of all managed hosts, their addresses, credentials, and metadata — here stored in `inventory.json`. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 11:54 AM EST.*
