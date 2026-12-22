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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port for Ansible playbook execution.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard UI. It is the only service declared in `profile_infra.yaml` for this node, and its detected state confirms it is actively running on port `8090`. No future services are planned.

### Loaded Models

```
loaded_models: []
```

This node hosts zero models. All [LLM](/06-learning/how-rag-works) inference is delegated to:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with state `enabled`, meaning it starts automatically on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`).

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (Ansible) |

### Drift Monitoring

The node's status is tracked across three dimensions:

- **Defined**: `active` (operator intent)
- **Detected**: `active` (machine-observed)
- **Future**: `active` (planned state)
- **Drift**: `none`

No discrepancies exist between declared and observed state. The node is fully converged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) identifying a machine on the network. |
| **Drift** | The divergence between declared intent (what you say should be true) and detected reality (what is actually observed). Zero drift means perfect convergence. |
| **Systemd** | The init system and service manager for most modern Linux distributions; handles starting, stopping, and monitoring services. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a central control node. |
| **Control plane** | The management layer responsible for orchestrating, deploying, and monitoring workloads — as opposed to the data plane, which handles actual computation. |
| **LLM** | Large Language Model — a neural network trained on text data, capable of generating and reasoning about language. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference and training. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **Inventory** | In Ansible, a structured list of managed nodes and their connection details (IP, SSH port, variables). |
| **Playbook** | An Ansible YAML file defining a sequence of tasks to execute on target nodes. |
| **Raphael** | The custom web UI and RAG system serving as the operator's dashboard for this homelab. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 01:39 PM EST.*
