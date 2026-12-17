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

All endpoint values are resolved at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service defined and detected on this node. No future services are planned.

### Loaded Models

None. The `loaded_models` array is empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet nodes. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future). Drift is computed by comparing defined vs. detected.

### Systemd Units

The node manages one systemd unit:

- **`raphael-web.service`** — listens on port `8090`, state `enabled` (starts on boot), currently `running`. This serves the Raphael dashboard UI.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 (running) | none |

Zero drift across all dimensions. The node is fully converged — its declared intent matches observed reality.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. It orchestrates:

- **`agx-orin`** — currently `unreachable` (drift: present). Runs Qdrant, Raphael-RAG, and llama-server when online.
- **`maynard-Z170N-Gaming-5`** — active, running `qwen2.5-coder-7b` on port `8080`.
- **`orin-nano`** — registered edge node.
- **`pihole`** — DNS/network management.

The control plane pushes configuration to these nodes via Ansible playbooks. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to machines. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between *defined* state (what you declared) and *detected* state (what's actually running). Zero drift = fully converged. |
| **Defined** | Operator-authored intent in `profile_infra.yaml`; the authoritative desired state. |
| **Detected** | Machine-observed reality; read-only, refreshed by discovery scans. |
| **Future** | Planned work excluded from drift calculations — a roadmap, not a current state. |
| **Ansible** | Automation tool that pushes configuration and playbooks from a control node to managed fleet nodes over SSH. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running workloads. |
| **Systemd** | The init system and service manager on modern Linux; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file — the configuration that tells systemd how to run a service (e.g., `raphael-web.service`). |
| **LLM** | Large Language Model — AI models trained on massive text corpora for generation and reasoning tasks. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference acceleration. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web` on port `8090`. |
| **Inventory** | The `inventory.json` file that stores live addresses, specs, and connection details for all fleet nodes. |
| **Playbook** | An Ansible script (YAML-based) that automates configuration tasks across nodes. |
| **x86_64** | The 64-bit Intel/AMD architecture — standard desktop/server CPU instruction set. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:24 PM EST.*
