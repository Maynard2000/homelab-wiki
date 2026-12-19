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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service defined and detected on this node. No future services are planned.

### Model Workloads

`loaded_models: []` — this node hosts zero models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet members. The `profile_infra.yaml` file serves as the authoritative state manifest, using a three-state semantics model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Drift Monitoring

The node's drift status is `none`, meaning all three dimensions — status, roles, and services — are in alignment between defined intent and detected reality. This is the cleanest state in the fleet; by contrast, `agx-orin` currently shows `drift: present` (defined as active but detected as unreachable).

### systemd Units

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No other systemd units are defined for this node in `profile_infra.yaml`.

### Fleet Position

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1 inference | none |
| `agx-orin` | tier-2 edge AI | present |

`ai-master` sits at the top of the operational hierarchy — it does not depend on other nodes for its own function, but other nodes depend on it for configuration management and deployment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.lan`) |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart |
| **Drift** | The divergence between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment |
| **Defined / Detected / Future** | The three-state model used in `profile_infra.yaml`: *defined* is authoritative operator intent, *detected* is machine-observed truth, *future* is planned-but-not-yet-implemented work |
| **Control Plane** | The management layer of a system — the node or set of services responsible for orchestrating, configuring, and monitoring other nodes rather than doing direct workload computation |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage fleets of machines over SSH |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference; `ai-master` has none |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090` from `ai-master` |

---
*Curated by Raphael from Git + RAG on 2026-12-19 01:38 AM EST.*
