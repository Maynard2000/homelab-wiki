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

The node is registered (`registered: true`) and reachable. All endpoint values resolve at runtime from `inventory.json`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet members. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like, and discovery refreshes the *detected* state for drift comparison.

### Systemd Unit

The sole service on this node is `raphael-web.service`, bound to port **8090**. It is managed via systemd (init system resolved from inventory). The unit is in `enabled` state, meaning it starts on boot.

### Drift & State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three states align: `defined: active`, `detected: active`, `future: active`, with `drift: none`. Both roles (`control-plane`, `ansible-orchestrator`) are defined and detected with no future additions planned.

### Fleet Context

`ai-master` sits at the top of the management hierarchy. It does not participate in inference. The GPU nodes it orchestrates are:

| Node | Accelerator | Role |
|---|---|---|
| `agx-orin` | Orin (nvgpu) | tier-2-deep-strategist |
| `maynard-Z170N-Gaming-5` | GTX 1080 Ti | tier-1-fast-tactician |

The inventory snapshot date is `2026-12-03T13:50:21Z`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means the system matches its specification. |
| **Control plane** | The management layer that orchestrates and configures other nodes, as opposed to the data plane which handles actual workloads. |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure and manage remote machines from a central control node. |
| **Playbook** | An Ansible YAML file containing a set of tasks to automate on target hosts. |
| **Inventory** | The Ansible (and homelab) record of all managed nodes, their addresses, specs, and roles — stored in `inventory.json`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **RAM** | Random Access Memory — volatile working memory; capacity here is resolved dynamically from inventory. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port 8090. |
| **Tier-1 / Tier-2** | Inference hierarchy: Tier-1 nodes handle fast, tactical requests; Tier-2 nodes handle deeper strategic reasoning. |
| **Variable interpolation** | Substituting `${INVENTORY.node.field}` placeholders with real values from `inventory.json` at parse time. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 09:36 PM EST.*
