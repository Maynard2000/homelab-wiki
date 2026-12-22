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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on its configured port for Ansible playbook execution.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

This node intentionally carries zero model workloads. Model inference is the responsibility of:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` via `llama-server.service`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` via `llama-server.service`

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, ensuring it starts on boot. No other systemd units are declared for this node in `profile_infra.yaml`.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible) |

Port `8090` serves the Raphael web dashboard. The SSH port is used by the Ansible orchestrator role to receive and execute playbooks against the fleet.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state document, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

[State semantics](/glossary#state-semantics) follow the homelab convention:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Drift Monitoring

Drift is computed by comparing `defined` vs. `detected` across status, roles, and services. For `ai-master`, all three dimensions match — drift is **none**. The `future` list is empty, meaning no planned changes are pending for this node.

### Relationship to Other Nodes

`ai-master` does not run inference services itself but orchestrates the nodes that do. The fleet topology:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |

All live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` per the architecture documentation (`ARCHITECTURE.md`).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines via SSH using declarative YAML playbooks. |
| **Control plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts and manages services on boot (e.g., systemd, SysVinit). |
| **JSON** | JavaScript Object Notation — a lightweight data-interchange format used here for `inventory.json`. |
| **Orchestrator** | A system or role that coordinates and automates the deployment and management of other systems. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **SSH** | Secure Shell — a cryptographic protocol for secure remote terminal access, used by Ansible to reach managed nodes. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages units (services, timers, mounts). |
| **TLA** | Three-Letter Acronym — a short abbreviation formed from initial letters (e.g., RAM, SSH, IaC). |
| **Unit** | In systemd, a unit is a single manageable component (service, socket, timer, etc.) identified by a `.service`, `.socket`, or similar suffix. |
| **x86_64** | The 64-bit CPU architecture used by most Intel and AMD desktop/server

---
*Curated by Raphael from Git + RAG on 2026-12-22 11:45 AM EST.*
