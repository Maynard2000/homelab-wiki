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

All address and port values resolve at render time from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design: `ai-master` is the orchestration brain, not an inference worker.

## Deployment & Wiring

### Ansible Orchestration

As the designated `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the canonical inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the desired state for every node in the fleet, including `ai-master` itself.

The state semantics follow a three-state model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, all three states are aligned: defined is `active`, detected is `active`, future is `active`, and drift is `none`. This means the node is operating exactly as intended with no configuration drift.

### Service Management

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) listening on port `8090`. It is set to `enabled` (starts on boot) and confirmed `running` by discovery. No future services are planned for this node.

### Fleet Position

`ai-master` sits at the top of the homelab hierarchy as the management node. It does not participate in inference routing or model serving. The GPU nodes it orchestrates are:

| Node | Role | Accelerator |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orin (nvgpu) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | GTX 1080 Ti |

Both of these nodes run `llama-server` on port `8080` with different models. `ai-master` ensures they are configured correctly but does not host or proxy their workloads directly.

### Drift Monitoring

The `profile_infra.yaml` file tracks drift per node across status, roles, and services. For `ai-master`, drift is **none** across all dimensions. This is the cleanest state a node can be in — the operator's declared intent and the machine's observed reality are in perfect sync.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing systems via declarative playbooks. |
| **Control Plane** | The management layer that orchestrates and configures other nodes, as opposed to running workloads itself. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | In Ansible, a structured list of managed nodes (hosts) with their connection details and variables. Here, `inventory.json` is the canonical source. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and configuration of other systems. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The operator-facing web dashboard for the homelab, served by `raphael-web` on port `8090` from `ai-master`. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages services via unit files. |
| **Unit** | A systemd unit file that defines how a service (or other resource) is started, stopped, and managed. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 09:41 PM EST.*
