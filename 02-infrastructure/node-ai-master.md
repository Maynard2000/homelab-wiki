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

The `raphael-web` service is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal: the control plane should be lean and stable.

### Model Workloads

`loaded_models: []` — this node hosts zero inference models. All LLM and AI workloads are delegated to:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` via `llama-server`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` via `llama-server`

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is enabled at boot and confirmed running. No additional systemd units, timers, or socket-activation configs are declared for this node.

### Network & Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | inbound (operator browser) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | inbound (Ansible, admin) |

No outbound-only ports are declared. The node communicates with fleet members via SSH on their respective SSH ports for Ansible task execution.

### Drift & Health

Drift is **none** across all dimensions. The node's defined state, detected state, and future state all read `active`. No remediation playbooks are needed. This is the cleanest drift posture in the fleet — contrast with `agx-orin`, which currently shows `drift: present` due to being unreachable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, commonly used for AI inference |
| **LLM** | Large Language Model — AI models trained on vast text corpora to generate and reason about language |
| **Drift** | Divergence between defined intent and detected reality — signals that a node has changed outside of IaC control |
| **Ansible** | Automation tool that executes playbooks (YAML task lists) across remote nodes over SSH |
| **systemd** | The default init system and service manager on most modern Linux distributions |
| **Control plane** | The management layer that orchestrates and monitors other nodes, as opposed to doing raw compute work |
| **Orchestrator** | The component or node responsible for coordinating deployment and configuration across a fleet |
| **Inventory** | The structured record (`inventory.json`) of all known nodes, their addresses, and hardware specs |
| **Playbook** | An Ansible YAML file containing a sequence of tasks to automate configuration on target nodes |
| **Raphael** | The homelab's operator-facing web dashboard and AI assistant interface |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:09 PM EST.*
