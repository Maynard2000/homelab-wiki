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

The node is **registered** (`registered: true`) in the inventory and reachable. All endpoint values resolve dynamically from `inventory.json`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts **zero models**. It is purely an orchestration and UI host. For comparison:

| Node | Model | Port |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `8080` |

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (mgmt) |

Port `8090` is the only application-level port. SSH access is used for Ansible playbook execution and administrative tasks.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state definition, with the latest inventory snapshot dated `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

### Drift Status

All three dimensions report **no drift**:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

This clean state means no remediation playbooks are needed for `ai-master` at this time.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet:

- **`maynard-Z170N-Gaming-5`** — tier-1 fast tactician, runs `qwen2.5-coder-7b` on a GTX 1080 Ti.
- **`agx-orin`** — tier-2 deep strategist, runs `Qwen4-35B-A3B-UD-IQ4_XS` on Jetson AGX Orin (currently unreachable, drift present).
- **`pihole`** — DNS/network management node.

The control plane coordinates configuration across all registered nodes via Ansible, ensuring defined intent propagates to detected reality.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means the system matches its specification. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An automation tool used here to configure and manage the homelab fleet from a central orchestrator node. |
| **Control plane** | The management layer responsible for coordinating, configuring, and monitoring other nodes — as opposed to the data plane, which handles actual workloads. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI model inference. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090`. |
| **`profile_infra.yaml`** | The canonical YAML file defining each node's hardware, roles, services, and state semantics. Schema version `1.0`. |
| **`inventory.json`** | The dynamic source of truth for live values (IPs, RAM, OS, etc.) interpolated into `profile_infra.yaml` via `${INVENTORY.*}` syntax. |
| **Tier-1 / Tier-2** | Inference hierarchy: tier-1 nodes handle fast, tactical queries; tier-2 nodes handle deeper strategic reasoning. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 09:40 PM EST.*
