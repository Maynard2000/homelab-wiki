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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service defined and detected on this node. No future services are planned.

### Loaded Models

None. The `loaded_models` array is empty. This node does not run any LLM inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet — it is the single source of truth for desired state.

The `profile_infra.yaml` file uses a three-state semantics model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### Systemd

The `raphael-web.service` unit is enabled at boot and currently running on port `8090`. This is the sole systemd-managed service on this node according to the infrastructure profile.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

### Playbook Wiring

As the Ansible orchestrator, `ai-master` connects to other nodes via SSH using the ports and addresses defined in their respective `endpoint` blocks in `profile_infra.yaml`. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`.

### Fleet Position

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1 inference | none |
| `agx-orin` | tier-2 edge worker | present |

`ai-master` manages the fleet but runs no inference itself. The `agx-orin` node currently shows drift (defined `active`, detected `unreachable`), making `ai-master`'s orchestration role critical for recovery playbooks.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and deploy software across multiple machines over SSH. |
| **Control plane** | The node responsible for managing and coordinating other nodes, rather than running primary workloads itself. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state on a node. Zero drift means reality matches intent. |
| **Defined / Detected / Future** | The three-state model used in `profile_infra.yaml`: *defined* is what the operator wants, *detected* is what the machine reports, *future* is planned but not yet active. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages service lifecycle (start, stop, enable at boot). |
| **LLM** | Large Language Model — the AI models (e.g., Qwen, Llama) that this fleet runs on GPU nodes, not on `ai-master`. |
| **Inventory** | The `inventory.json` file that stores live addresses, specs, and connection details for every node in the fleet. |
| **Playbook** | An Ansible YAML file containing a sequence of tasks executed against target nodes to configure or deploy software. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:34 PM EST.*
