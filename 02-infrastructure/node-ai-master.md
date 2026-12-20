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

All address fields resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### Loaded Models

```
loaded_models: []
```

No models are loaded. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document, with a last snapshot timestamp of `2026-12-03T13:50:21Z`.

### Drift Monitoring

The state semantics in `profile_infra.yaml` define three dimensions:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three dimensions align: status is `active` across defined, detected, and future. Drift is `none`. No remediation is needed.

### Fleet Context

`ai-master` sits alongside the following nodes in the fleet:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `orin-nano` | (registered) | (per inventory) |
| `pihole` | (registered) | none |

The architecture follows a hub-and-spoke model: `ai-master` orchestrates, GPU nodes compute.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **RAM** | Random Access Memory — the node's volatile working memory, measured in GB. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and Ansible communication. |
| **systemd** | The init system and service manager for Linux; controls which services start on boot and how they run. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a central orchestrator. |
| **Drift** | The divergence between *defined* intent (what should be) and *detected* reality (what is). Zero drift means perfect alignment. |
| **Control plane** | The management layer that oversees configuration, deployment, and monitoring without running primary workloads itself. |
| **Hub-and-spoke** | A network topology where a central node (`ai-master`) coordinates communication and tasks with peripheral nodes. |
| **Playbook** | An Ansible YAML file containing a sequence of tasks to automate configuration or deployment. |
| **Inventory** | The `inventory.json` file that stores live addresses, specs, and connection details for every node in the fleet. |
| **Raphael** | The web-based operator dashboard hosted on `ai-master` at port `8090`, serving as the UI for homelab management. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:07 AM EST.*
