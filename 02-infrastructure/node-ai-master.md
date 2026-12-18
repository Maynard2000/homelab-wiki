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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference engines (llama-server, qdrant, raphael-rag) are deployed here; those run on `agx-orin` and `maynard-Z170N-Gaming-5`.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned. No future roles or services are planned. Drift is **none**.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), consistent with the node's OS configuration.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible/orchestration) |

Port `8090` is the sole application-facing port. SSH access is used by the Ansible orchestrator role to push playbooks to other fleet nodes.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the source of truth for fleet configuration. The IaC repository lives at `~/homelab-iac`, with the inventory snapshot dated `2026-12-03T13:50:21Z`. Playbooks issued from this node manage service lifecycle, role assignment, and drift detection across all registered nodes.

### Fleet Position

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

`ai-master` sits above the inference tier. It does not serve models directly but coordinates the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific machine (e.g., `ai-master.homelab.local`). |
| **Drift** | Divergence between defined intent (what the operator wants) and detected reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **Systemd** | The init system and service manager for most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Ansible** | An agentless automation tool that uses SSH to configure and manage remote machines from a central control node. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to the data plane, which handles actual workloads. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training. |
| **Playbook** | An Ansible file (YAML) containing a sequence of tasks to automate configuration or deployment across target hosts. |
| **Inventory** | A structured record (here, `inventory.json`) of all nodes, their endpoints, hardware specs, and roles — the single source of truth for fleet membership. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web` on port `8090` from `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 03:38 PM EST.*
