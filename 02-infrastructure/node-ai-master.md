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

This is the **Raphael web UI** — the operator-facing dashboard that surfaces fleet status, model availability, and infrastructure health. It is the only service running on this node, consistent with its orchestration-only role.

### Loaded Models

None. The `loaded_models` list is empty. No LLM or inference workloads execute on `ai-master`.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the designated `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a last snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, all three tiers agree: status is `active` across defined, detected, and future states, yielding zero drift.

### Fleet Position

| Node | Role | Drift |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | none |
| `agx-orin` | tier-2-deep-strategist | present |

`ai-master` is the only node with zero drift and zero model load — a clean control plane that delegates all GPU work downstream.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers via declarative config files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **LLM** | Large Language Model — an AI model trained on text to generate and reason about language. |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active processes. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **systemd** | The init system and service manager on most modern Linux distributions; controls which services start at boot. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a single control node. |
| **Drift** | A mismatch between *defined* intent (what should be) and *detected* reality (what is). Zero drift means the node matches its spec exactly. |
| **Control plane** | The management layer that orchestrates other nodes rather than doing direct workload computation. |
| **Orchestrator** | The component or node responsible for issuing commands and coordinating configuration across a fleet. |
| **Inventory** | A structured record (here, `inventory.json`) of all nodes, their addresses, hardware specs, and roles. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:25 PM EST.*
