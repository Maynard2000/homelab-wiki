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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

Explicitly empty. This node does not host any LLM or inference model. All model serving is delegated to:

- **`agx-orin`** — `llama-server` on port `8080` (Qwen4-35B-A3B-UD-IQ4_XS)
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` (qwen2.5-coder-7b)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Ports

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator browser) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible, admin) |

Port `8090` is the only application-level port. SSH access is required for Ansible playbook execution — as the orchestrator, `ai-master` needs network reachability to all other fleet nodes.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a last snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, all three tiers are aligned: defined, detected, and future states are all `active`, with zero drift.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the tiered inference architecture (tier-1 fast-tactician, tier-2 deep-strategist) that governs `maynard-Z170N-Gaming-5` and `agx-orin` respectively. Its role is purely operational — it manages the fleet, not the models.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.lan`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **unit** | A systemd unit file — a configuration file that tells systemd how to manage a service, mount, timer, or other system component. |
| **drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means the system matches its specification exactly. |
| **orchestrator** | A node or tool that coordinates and automates configuration, deployment, and lifecycle management across multiple machines. |
| **control plane** | The management layer of a system — responsible for decision-making, configuration, and coordination, as opposed to the data plane which handles actual workloads. |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active processes. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training. |
| **LLM** | Large Language Model — an AI model trained on vast text corpora to generate, summarize, and reason about language. |
| **Raphael** | The operator-facing web dashboard for this homelab, served by `raphael-web.service` on port `8090`. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a knowledge retrieval system to ground responses in factual data. |
| **inventory.json** | The central file in the homelab IaC repo that stores live addresses, hardware specs, and connection details for every registered node. |
| **profile_infra.yaml** | The authoritative state manifest defining each node's roles, services, hardware, and drift status. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:39 PM EST.*
