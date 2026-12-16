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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet — it is the single point from which all infrastructure changes are issued.

The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest. It uses a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is `none` across all dimensions.

### Systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No other systemd units are declared for this node in the infrastructure profile.

### Network Exposure

| Port | Service | Access |
|---|---|---|
| `8090` | `raphael-web` | Operator dashboard |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Ansible orchestration |

Port `8090` is the only application-level port. SSH access is used for Ansible playbook execution and remote management.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

### Relationship to Other Nodes

`ai-master` does not run inference services. It orchestrates:

- **`agx-orin`** — tier-2 deep strategist, edge AI worker (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — tier-1 fast tactician, bare-metal inference (active, running `qwen2.5-coder-7b`)
- **`orin-nano`** — registered edge node
- **`pihole`** — DNS/network services

The control plane manages their lifecycle but hosts none of their workloads locally.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to configure multiple machines over SSH. |
| **Control plane** | The node responsible for orchestrating and managing other nodes, rather than running workloads itself. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | The component or node that coordinates and automates the deployment and configuration of other systems. |
| **RAM** | Random Access Memory — the system's working memory. |
| **Raphael** | The operator-facing web UI and knowledge system for this homelab, hosted on `ai-master` at port 8090. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access, used by Ansible to execute playbooks on target nodes. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Manages service units (start, stop, enable at boot). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:17 AM EST.*
