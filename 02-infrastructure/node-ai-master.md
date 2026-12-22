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

[Drift](/glossary#drift) status is **none** — defined intent matches detected reality across all dimensions (status, roles, services).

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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory (`registered: true`).

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` (systemd intent) and detected as `running` (observed reality), confirming zero drift on the service layer.

No other services are defined, detected, or planned (`future: []`). The node is intentionally minimal: one service, one purpose.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference model. Model workloads are distributed across:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` (tier-2 deep strategist)
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` (tier-1 fast tactician)

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is managed by systemd (the init system resolved from inventory). It is configured as `enabled`, meaning it starts automatically on boot. The service binds to port `8090` and serves the Raphael dashboard.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) defines the declarative intent for every node, including `ai-master` itself.

Key [IaC](/glossary#iac) paths:

| Path | Purpose |
|---|---|
| `~/homelab-iac` | Root of the IaC repository |
| `~/homelab-iac/inventory.json` | Live addresses, specs, credentials |
| `profile_infra.yaml` | Declarative node profiles & drift baseline |

### Drift Detection

The state semantics in `profile_infra.yaml` define three layers:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, all three layers align: status is `active` across defined, detected, and future. Roles match exactly. The single service (`raphael-web`) is both defined and detected. Drift is **none**.

### Network Considerations

`ai-master` communicates with the fleet over SSH using the port defined in `inventory.json`. As the orchestrator, it initiates connections outward to all other nodes. No inbound ports beyond `8090` (Raphael web UI) are defined in the service manifest.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that configures and manages remote machines using YAML-based playbooks. No agent required — it uses SSH. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other systems, as opposed to doing the actual work (like inference). |
| **Drift** | The difference between what you *intended* a system to look like (defined) and what it *actually* looks like (detected). Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual configuration. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, or reason about language. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple other machines. |
| **RAM** | Random Access Memory — the working memory of a computer. More RAM allows larger models and more concurrent tasks. |
| **SSH** | Secure Shell — a protocol for encrypted remote login and command execution over a network. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. Manages which services start on boot and keeps them running. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/laptop CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:01 PM EST.*
