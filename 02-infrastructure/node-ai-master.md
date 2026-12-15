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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detected state, contributing to the zero-drift status.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal: the control plane should be lean, stable, and focused on orchestration duties.

### Loaded Models

```
loaded_models: []
```

Empty. This node hosts no LLM or inference workloads. Model serving is delegated to:

- **`agx-orin`** — `llama-server` on port `8080` (Qwen4-35B-A3B-UD-IQ4_XS)
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` (qwen2.5-coder-7b)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, running on port `8090`. It is enabled at boot and confirmed running by discovery. No other systemd units are managed on this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like, and discovery refreshes what each node *actually* looks like. Drift is computed by comparing `defined` vs. `detected` states.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |
| `8090` | raphael-web | HTTP |

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

The node is fully converged. No remediation playbooks are needed.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it:

1. **Orchestrates** configuration across all registered nodes via Ansible.
2. **Hosts the Raphael web UI** (`raphael-web` on `:8090`) for operator interaction.
3. **Tracks state** through `profile_infra.yaml` and `inventory.json`, maintaining the defined-vs-detected comparison that powers drift detection.

The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) reflects the last full discovery pass.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means full convergence. |
| **Defined** | Operator-authored intent in `profile_infra.yaml`; the authoritative desired state. |
| **Detected** | Machine-observed reality, refreshed by automated discovery; read-only. |
| **Future** | Planned work excluded from drift calculations — aspirational state. |
| **Control Plane** | The management layer that orchestrates and configures other nodes rather than doing direct workload computation. |
| **Ansible Orchestrator** | The node from which Ansible playbooks are run to configure the rest of the fleet. |
| **LLM** | Large Language Model — AI models (like Qwen or GPT variants) that generate text and code. |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files like `raphael-web.service`. |
| **Unit** | A systemd-managed service, timer, or other resource defined by a `.service` or `.timer` file. |
| **Inventory** | The `inventory.json` file containing live addresses, specs, and connection details for all nodes. |
| **Raphael** | The homelab's operator-facing web dashboard and AI assistant interface. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 05:30 AM EST.*
