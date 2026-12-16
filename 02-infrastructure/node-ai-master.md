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

This is the operator-facing Raphael dashboard. No other services are defined, detected, or planned for this node. The `future` list is empty — no additional workloads are scheduled here.

### Model Workloads

`loaded_models: []` — this node hosts zero inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

### Drift Monitoring

Drift is computed by comparing `defined` vs. `detected` states. For `ai-master`, drift is **none** across all dimensions:

- Status: `defined: active` → `detected: active` ✓
- Roles: both lists contain `control-plane` and `ansible-orchestrator` ✓
- Services: `raphael-web` on port `8090` is defined, enabled, and detected as running ✓

This clean drift state means no remediation playbooks are needed for this node.

### Network Exposure

The only network-exposed service is `raphael-web` on port `8090`. SSH access is available on the configured `ssh_port` from `inventory.json`. No other ports are open or defined.

### Systemd Unit

The `raphael-web.service` unit is enabled at boot and currently running. As the sole service on this node, it is the critical process to monitor — if it fails, the operator dashboard becomes unavailable.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Inference target; currently unreachable (drift: present) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Inference target; active, running `qwen2.5-coder-7b` |
| `pihole` | DNS | Registered; managed via same IaC repo |

`ai-master` does not directly serve inference requests. It orchestrates configuration across these nodes and presents the Raphael UI for operator interaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **Ansible** | An automation tool that executes playbooks (YAML-based task lists) to configure and manage remote machines over SSH. |
| **Playbook** | A YAML file containing ordered tasks that Ansible executes against target hosts. |
| **Inventory** | A JSON or YAML file listing all managed nodes, their addresses, and connection details. |
| **Systemd** | The init system and service manager on modern Linux; manages daemons via `.service` unit files. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **Control Plane** | The management layer that orchestrates and configures other systems, as opposed to running primary workloads. |
| **Raphael** | The operator-facing web dashboard hosted on `ai-master`, providing visibility into the homelab. |
| **Schema Version** | A version tag on a configuration file ensuring parsers and tools interpret the structure correctly. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:05 PM EST.*
