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

The node is **registered** (`registered: true`) in the inventory, meaning it is actively tracked by discovery and Ansible.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in the profile and confirmed `running` by detection. No other services are defined, detected, or planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts **zero models**. All LLM inference is delegated to:

- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS` (port `8080`)
- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-7b` (port `8080`)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved dynamically from inventory). The unit is set to `enabled`, ensuring it starts on boot. No additional systemd units, timers, or socket-activation configs are declared for this node.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (admin) |

Port `8090` is the only application-level port. SSH access is managed via the standard inventory-resolved port.

### Ansible & Playbooks

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state document, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Drift

Drift is **none**. Both defined and detected states agree on roles (`control-plane`, `ansible-orchestrator`), services (`raphael-web` on `8090`), and status (`active`). No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted remote terminal protocol used for admin access |
| **LLM** | Large Language Model — AI models like Qwen that generate text and code |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel compute, used for AI inference |
| **Drift** | Mismatch between declared intent (`defined`) and actual observed state (`detected`) |
| **Orchestrator** | The node or tool that coordinates and automates tasks across other machines |
| **Control Plane** | The management layer that configures and monitors other nodes, as opposed to running workloads |
| **Systemd** | The init system and service manager on most modern Linux distributions |
| **RAG** | Retrieval-Augmented Generation — technique where an LLM pulls in external knowledge before answering |
| **Inventory** | The JSON file (`inventory.json`) that lists all nodes, their IPs, specs, and connection details |
| **Playbook** | An Ansible YAML file containing a set of tasks to automate configuration on target nodes |
| **Schema version** | A version tag (`1.0`) on `profile_infra.yaml` ensuring structural compatibility |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:03 AM EST.*
