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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in the profile and confirmed `running` in detection, with no drift.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal: the control plane's job is to manage other machines, not to host workloads.

### Loaded Models

```
loaded_models: []
```

Empty. No LLM or inference models are loaded on `ai-master`. This is by design — model serving is delegated to `agx-orin` (Qwen4-35B-A3B) and `maynard-Z170N-Gaming-5` (qwen2.5-coder-7b).

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the system init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, meaning it starts on boot. Detection confirms it is currently `running` on port `8090`.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator browser) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible, admin) |

Port `8090` is the only application-level port. SSH access is used by Ansible for playbook execution across the fleet.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The profile file `profile_infra.yaml` (schema version `1.0`) defines the desired state for all nodes, and `ai-master` itself is one of the managed nodes within that inventory.

The state semantics follow a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, `defined` and `detected` are in full alignment. No drift exists.

### Drift Status

```
defined: active
detected: active
future: active
drift: none
```

All three dimensions agree. The node is healthy, correctly configured, and has no pending changes.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master |
| `orin-nano` | (registered) | Managed by ai-master |
| `pihole` | (registered) | Managed by ai-master |

`ai-master` does not depend on other nodes for its own operation. It is the root of the management tree.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines using YAML-based playbooks. |
| **Control plane** | The node responsible for managing, configuring, and orchestrating other nodes — as opposed to running workloads. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts and manages services on boot (e.g., systemd, SysVinit). |
| **LLM** | Large Language Model — an AI model trained on text data to generate and process language. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given access to external knowledge sources to improve accuracy. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The most common init system and service manager on modern Linux distributions. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 10:43 AM EST.*
