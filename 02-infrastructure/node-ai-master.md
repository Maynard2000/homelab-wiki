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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable and confirmed active by discovery.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by detection. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

The node hosts zero models. This is by design — `ai-master` is the brain, not the brawn.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

### Drift Detection

Drift is computed by comparing `defined` vs. `detected` states. For `ai-master`, drift is **none** across all dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | `control-plane`, `ansible-orchestrator` | none |
| Services | `raphael-web` :8090 | `raphael-web` :8090 running | none |

### Systemd Unit

The `raphael-web.service` unit is managed by the node's init system (resolved dynamically from inventory). It is configured as `enabled`, meaning it starts on boot. The service binds to port `8090` and serves the Raphael dashboard.

### Fleet Position

`ai-master` sits at the top of the fleet hierarchy. It does not participate in the tiered inference architecture (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs `maynard-Z170N-Gaming-5` and `agx-orin` respectively. Instead, it orchestrates those nodes via Ansible and provides the web interface through which the operator monitors and controls the entire lab.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **Ansible** | An automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual observed state). Zero drift means intent matches reality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. `ai-master` has none. |
| **Init system** | The process manager that starts services at boot (e.g., systemd, SysVinit). Resolved dynamically from inventory. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **Raphael** | The homelab's operator-facing web UI and knowledge system, served by `raphael-web.service` on port 8090. |
| **SSH** | Secure Shell — the encrypted protocol used for remote command execution and file transfer between nodes. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., IaC, FQDN). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 02:26 AM EST.*
