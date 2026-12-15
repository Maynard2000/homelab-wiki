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

The node is **registered** (`registered: true`) in the inventory, meaning it is discoverable and reachable by the Ansible orchestrator.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal: the control plane should remain lean to avoid resource contention with Ansible playbook execution.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference workloads. Model serving is delegated to:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (active)

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is managed by the system init system (resolved from `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts on boot. The service listens on port **8090** and is confirmed running by discovery.

### Ports

| Port | Service | Direction |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible) |
| `8090` | raphael-web | Inbound (operator) |

SSH access is the primary channel for Ansible orchestration. Port 8090 serves the Raphael dashboard to the operator's browser.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with inventory sourced from `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file defines the declarative state for all nodes, including `ai-master` itself.

The state semantics follow a three-tier model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three tiers are aligned: defined matches detected, and no future changes are planned.

### Drift Status

```
defined: active
detected: active
drift: none
```

Zero drift across status, roles, and services. The node is in a clean, converged state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`) |
| **SSH** | Secure Shell — encrypted protocol for remote command execution; the transport Ansible uses to reach nodes |
| **Drift** | Divergence between defined intent and detected reality; zero drift means the node matches its declared state |
| **Orchestrator** | The node that runs Ansible playbooks to configure and manage other nodes in the fleet |
| **Control plane** | The management layer of a system — responsible for coordination, not data processing |
| **Systemd** | The init system and service manager for modern Linux; manages unit files like `raphael-web.service` |
| **Unit** | A systemd-managed service definition (e.g., `raphael-web.service`) that controls how a program starts, stops, and restarts |
| **LLM** | Large Language Model — an AI model capable of text generation, inference, and reasoning tasks |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference acceleration |
| **Raphael** | The operator-facing web UI for the homelab, served by `raphael-web.service` on port 8090 |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:56 AM EST.*
