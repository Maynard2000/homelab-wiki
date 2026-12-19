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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service declared on this node, reinforcing its role as a lightweight management endpoint rather than a workload host.

### Loaded Models

```
loaded_models: []
```

No models are loaded. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with `inventory.json` as the single source of truth for node addresses, credentials, and hardware specs. The `profile_infra.yaml` file references this inventory via `${INVENTORY.<node>.<key>}` interpolation, keeping secrets and addresses out of the profile definitions.

### Systemd Unit

The `raphael-web.service` unit is declared as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`. No additional units, timers, or cron jobs are declared for this node.

### Network Exposure

Port `8090` is the sole externally reachable service port. SSH access is available on the configured `ssh_port` from `inventory.json`. No other ports are declared in the profile.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master; currently unreachable (drift: present) |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master; active, running qwen2.5-coder-7b |
| `pihole` | DNS | Managed by ai-master; registered |

`ai-master` does not depend on any other node for its own operation. It is the orchestrator — the other nodes are its targets.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. It is agentless, communicating over SSH. |
| **Control plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle decisions — as opposed to the data plane, which handles actual workloads. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the system matches its blueprint exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`), including both hostname and domain suffix. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and management of other systems. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. More RAM allows more processes and larger datasets to be held in active use. |
| **Raphael** | The operator-facing web UI for this homelab, served by `raphael-web.service` on port 8090. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over an unsecured network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. It manages system startup, service lifecycle, and logging. |
| **x86_64** | A CPU architecture (also called amd64) used by most Intel and AMD desktop/server processors. Distinguishes from ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 09:22 AM EST.*
