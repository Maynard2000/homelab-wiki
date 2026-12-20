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

All address and identity values resolve at runtime from `inventory.json`. The node is fully registered and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard for the Raphael system. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state — no drift. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

This node hosts **zero models**. It is purely an orchestration and UI host. Model inference is handled by:

- **`agx-orin`** — Qwen4-35B-A3B-UD-IQ4_XS (tier-2 deep strategist)
- **`maynard-Z170N-Gaming-5`** — qwen2.5-coder-7b (tier-1 fast tactician)

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

The state semantics follow a three-state model:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

### Systemd Unit

The sole service on this node is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

No additional systemd units, Docker containers, or cron jobs are declared for `ai-master` in the canonical configuration.

### Drift Assessment

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

This node is fully converged. No remediation playbooks are needed.

### Fleet Position

`ai-master` sits at the top of the homelab hierarchy as the management brain. It does not participate in the inference pipeline. Its only network-facing service is the Raphael web dashboard on port `8090`, which provides the operator with fleet visibility, model status, and orchestration controls.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines via YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and directing other nodes — as opposed to doing the actual work. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state). Zero drift means perfect convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates tasks across other machines. |
| **RAM** | Random Access Memory — the working memory of a computer. |
| **Raphael** | The operator-facing web UI and RAG system for this homelab, providing dashboards and AI-assisted management. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access to machines. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 03:57 PM EST.*
