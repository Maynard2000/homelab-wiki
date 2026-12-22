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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on the configured port for Ansible playbook execution.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No future services are planned for this node.

### Loaded Models

```
loaded_models: []
```

This node intentionally carries zero model workloads. Model inference is handled by:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is managed by systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

The unit file is deployed via Ansible playbooks from the `~/homelab-iac` repository. Since `ai-master` is the Ansible orchestrator itself, its own service configuration is managed through the same playbook infrastructure it drives for other nodes.

### Ansible Orchestration

The IaC repository lives at `~/homelab-iac`. The `profile_infra.yaml` file serves as the declarative source of truth for all node definitions, with live values interpolated from `inventory.json`. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`.

Key orchestration responsibilities:

1. **Playbook dispatch** — `ai-master` issues Ansible playbooks to all registered nodes
2. **Inventory management** — maintains `inventory.json` with live addresses and specs
3. **Profile authority** — `profile_infra.yaml` defines intent (`defined`) and tracks observed reality (`detected`) for drift detection

### Port Map

| Port | Service | Direction |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH (Ansible) | inbound |
| `8090` | `raphael-web` | inbound |

### Drift Detection

The state semantics follow a three-layer model:

- **`defined`** — operator-authored intent; authoritative
- **`detected`** — machine-observed reality; read-only, refreshed by discovery
- **`future`** — planned work; excluded from drift calculations

For `ai-master`, all three layers agree: status is `active`, roles are `control-plane` and `ansible-orchestrator`, and the single service `raphael-web` is both defined and running. Drift is **none**.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer of a system — the node or set of nodes responsible for coordinating, configuring, and monitoring other nodes rather than doing direct work. |
| **Drift** | A mismatch between what the operator *intends* a system to look like (`defined`) and what it *actually* looks like (`detected`). Zero drift means intent and reality are in sync. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.lan`), as opposed to a bare hostname. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI model inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and lifecycle of other systems. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution, commonly used by Ansible to manage servers. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **Unit** | In systemd, a unit is a single manageable piece of configuration — a service, mount point, timer, etc. `raphael-web.service` is a service unit. |
| **YAML** | Yet Another Markup Language — a human-readable data format used extensively in Ansible playbooks and configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:16 AM EST.*
