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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines (llama-server, raphael-rag, qdrant) are deployed here; those live on the GPU nodes.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined**: Operator-authored intent — `active`
- **Detected**: Machine-observed reality — `active`
- **Future**: Planned state — `active`
- **Drift**: `none` — all three states agree

This clean drift status means no reconciliation playbooks are needed for `ai-master`. The node is exactly where the operator intends it to be.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **source of truth for Ansible execution**. The IaC repository lives at `~/homelab-iac`, and the inventory snapshot is tracked in `profile_infra.yaml` (schema version `1.0`, last snapshot `2026-12-03T13:50:21Z`). Playbooks authored on this node target the full fleet — `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and any future nodes.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application port. SSH access uses the port defined in `inventory.json`.

### Systemd Units

The node runs `raphael-web.service` as a systemd-managed unit in `enabled` state, ensuring it starts on boot. No other custom units are defined for this node in `profile_infra.yaml`.

### Fleet Position

`ai-master` sits at the top of the orchestration hierarchy. It does not participate in inference routing, model serving, or vector database operations. Its architecture is intentionally lean — a single web service and the Ansible toolchain — keeping the control plane lightweight and reliable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control Plane** | The management layer that orchestrates other nodes; it issues commands but does not run workloads itself. |
| **Drift** | The difference between defined intent (what the operator wants) and detected reality (what the machine is actually doing). `none` means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for AI inference and parallel computation. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication on the web. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system that coordinates and automates the deployment and management of other systems or services. |
| **RAM** | Random Access Memory — the volatile memory used by a machine during operation. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start and stop. |
| **TCP** | Transmission Control Protocol — a core internet protocol that provides reliable, ordered communication between machines. |
| **Unit** | In systemd, a unit is a configuration file that defines a service, mount, timer, or other system resource. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 02:19 AM EST.*
