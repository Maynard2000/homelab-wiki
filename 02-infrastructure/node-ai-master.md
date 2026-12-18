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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service defined and detected on this node. No future services are planned.

### Loaded Models

None. The `loaded_models` array is empty. This node does not run any LLM or inference workloads. Model serving is handled by:

- `maynard-Z170N-Gaming-5` → `qwen2.5-coder-7b` on port `8080`
- `agx-orin` → `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080`

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined with `state: enabled`, meaning it starts on boot. Detection confirms it is currently `running` on port `8090`. No additional systemd units are managed on this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future).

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
| Services | raphael-web:8090 | raphael-web:8090 | none |

Zero drift across all dimensions. The node is fully converged.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet:

- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician, bare-metal inference (GTX 1080 Ti), runs `qwen2.5-coder-7b`
- **`agx-orin`** — Tier-2 deep strategist, edge AI worker (Jetson AGX Orin), currently unreachable with drift present
- **`orin-nano`** — Registered, specs resolved from inventory
- **`pihole`** — DNS management, registered

The control plane manages all of these via Ansible playbooks driven from `ai-master`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted remote terminal protocol for administering machines |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain suffix (e.g., `ai-master.home.lan`) |
| **Drift** | The gap between *defined* intent (what should be) and *detected* reality (what is). Zero drift = fully converged |
| **Defined** | Operator-authored intent in config files; the authoritative "source of truth" |
| **Detected** | Machine-observed reality; read-only state refreshed by automated discovery |
| **Future** | Planned work excluded from drift calculations — a roadmap, not a current state |
| **Control Plane** | The management layer that configures and monitors other nodes, as opposed to doing the actual work |
| **Ansible** | An automation tool that pushes configuration to remote servers over SSH using YAML playbooks |
| **Systemd** | The init system and service manager on modern Linux; manages which services start on boot |
| **LLM** | Large Language Model — an AI model trained on text that can generate, summarize, and reason about language |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, used here for AI inference |
| **Tier-1 / Tier-2** | Inference priority tiers: Tier-1 is fast/low-latency, Tier-2 is deeper/slower reasoning |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web` on port `8090` |
| **Inventory** | The `inventory.json` file that stores live addresses, specs, and connection details for every node |
| **Playbook** | An Ansible YAML file describing a sequence of configuration tasks to execute on target nodes |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:10 AM EST.*
