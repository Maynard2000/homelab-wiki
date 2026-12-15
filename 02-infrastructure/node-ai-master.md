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
| Registered | `true` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and detected as `running`, confirming zero drift on service state.

No other services are defined, detected, or planned for this node. The `future` list is empty.

### Loaded Models

```
loaded_models: []
```

This node hosts zero inference models. It is purely an orchestration and UI host.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Systemd Unit

The `raphael-web.service` unit manages the web UI on port `8090`. It is configured as `enabled` (starts on boot) and confirmed `running` by discovery.

### Fleet Position

`ai-master` sits at the top of the node hierarchy as the management brain. It does not participate in inference routing or model serving. The GPU nodes handle all LLM workloads:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

### Drift Status

All three dimensions — status, roles, and services — show **zero drift**. Defined intent matches detected reality exactly. No remediation playbooks are needed for this node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a node (e.g., `ai-master.home.local`) |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means the node matches its specification exactly |
| **Ansible** | An automation tool used to configure and manage fleets of machines by issuing playbooks — YAML-based scripts that describe desired system state |
| **Playbook** | An Ansible script defining a sequence of tasks to configure or deploy across target nodes |
| **Systemd** | The init system and service manager on modern Linux distributions; manages daemons via unit files |
| **Unit** | A systemd configuration file (e.g., `raphael-web.service`) that defines how a service starts, stops, and behaves |
| **Control Plane** | The management layer of a system — responsible for orchestration, configuration, and oversight rather than direct workload execution |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, commonly for AI inference |
| **LLM** | Large Language Model — an AI model capable of text generation and reasoning, served here via `llama-server` |
| **Raphael** | The operator-facing web UI for this homelab, served by `raphael-web.service` on port `8090` |
| **Inventory** | The `inventory.json` file that stores live addresses, specs, and connection details for every node in the fleet |
| **Profile** | `profile_infra.yaml` — the authoritative state manifest declaring defined, detected, and future roles/services for each node |

---
*Curated by Raphael from Git + RAG on 2026-12-14 11:21 PM EST.*
