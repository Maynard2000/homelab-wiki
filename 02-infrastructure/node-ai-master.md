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

The endpoint block is registered (`registered: true`) and resolved at runtime from `inventory.json`. SSH access from the orchestrator context uses the port declared here.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service defined, detected, and running on this node. No future services are planned.

### Model Workloads

`loaded_models` is an **empty list**. This node does not run any LLM or inference model. All model serving is delegated:

- **`maynard-Z170N-Gaming-5`** — serves `qwen2.5-coder-7b` on port `8080` (tier-1 fast tactician)
- **`agx-orin`** — serves `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (tier-2 deep strategist; currently unreachable with drift present)

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`. No additional units, timers, or socket-activation configurations are declared for this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The `iac_repo` is located at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with an inventory snapshot dated `2026-12-03T13:50:21Z`.

State semantics follow a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Only port `8090` is service-bound. The SSH port is dynamically resolved from inventory.

### Drift & Health

All three status dimensions (`defined`, `detected`, `future`) report `active`. Drift is **none**. This node is fully converged — no configuration gaps, no stale services, no unplanned workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using declarative YAML playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, deploying, and monitoring other nodes — as opposed to running primary workloads. |
| **Drift** | A mismatch between declared intent (`defined`) and observed reality (`detected`). Zero drift means the node matches its expected state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to this host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data for generation and reasoning tasks. |
| **Orchestrator** | The component or node that coordinates and automates actions across other systems. |
| **Playbook** | An Ansible YAML file containing a list of tasks or roles to execute on target hosts. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **Raphael** | The custom web UI and RAG system serving as the operator dashboard for this homelab. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a vector database for knowledge-grounded responses. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access to the node. |
| **Systemd** | The init system and service manager for Linux; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file — a configuration that describes a service, mount, timer, or other system resource. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 06:57 AM EST.*
