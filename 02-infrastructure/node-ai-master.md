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

The node is **registered** (`registered: true`) and reachable. All endpoint values resolve dynamically from `inventory.json`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model workloads are assigned to:

- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` on port `8080` (tier-1 fast tactician)
- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (tier-2 deep strategist)

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed via `raphael-web.service`, a systemd unit file. The unit is set to `enabled`, meaning it starts automatically on boot. The service listens on **port 8090**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

Zero drift across all dimensions. The node is fully converged — what the operator intends is exactly what the machine is doing.

### Fleet Context

`ai-master` sits at the top of a three-node compute fleet:

| Node | Arch | Accelerator | Drift |
|---|---|---|---|
| `ai-master` | x86_64 | none | none |
| `maynard-Z170N-Gaming-5` | x86_64 | GTX 1080 Ti | none |
| `agx-orin` | aarch64 | Orin (nvgpu) | present |

Note that `agx-orin` currently shows **drift: present** — its defined state is `active` but detected state is `unreachable`, and its detected roles/services lists are empty. This is the only node in the fleet with active drift.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolation (`${INVENTORY.ai-master.*}`) resolves against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. `ai-master` is the node that runs these playbooks. |
| **Control plane** | The management layer of a system — the part that makes decisions and issues commands, as opposed to the data plane which does the actual work. Here, `ai-master` decides what to configure but doesn't run models itself. |
| **Drift** | The difference between *defined* state (what the operator wants) and *detected* state (what the machine is actually doing). Zero drift means perfect convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), as opposed to a bare hostname or raw IP address. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. `ai-master` has none; other nodes do. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files (like YAML) rather than manual configuration. The homelab uses `profile_infra.yaml` as its IaC manifest. |
| **Orchestrator** | A system that coordinates and automates the deployment, configuration, and management of other systems. `ai-master` orchestrates the fleet via Ansible. |
| **Playbook** | An Ansible YAML file that defines a set of tasks to execute on target nodes. Playbooks are issued *from* `ai-master` *to* the rest of the fleet. |
| **Raphael** | The name of the homelab's AI assistant system and its associated web UI. `raphael-web` is the dashboard service running on `ai-master:8090`. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Services like `raphael-web.service` are managed as systemd units. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. Both `ai-master` and `maynard-Z170N-Gaming-5` use this architecture. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:09 PM EST.*
