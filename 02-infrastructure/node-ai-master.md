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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference runtimes (llama-server, qdrant, raphael-rag) are deployed here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### State Semantics

The node's status block follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

For `ai-master`, all three states are `active`, and `drift: none` confirms zero divergence.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state manifest, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader service topology:

| Node | Service | Port |
|---|---|---|
| `ai-master` | raphael-web | `8090` |
| `agx-orin` | qdrant | `6333` |
| `agx-orin` | raphael-rag | `8002` |
| `agx-orin` | llama-server | `8080` |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` |

`ai-master`'s port `8090` is unique in the fleet — no collision with inference endpoints.

### Drift & Health

With `drift: none` and `loaded_models: []`, `ai-master` is a clean, stable control node. No future roles or services are planned. Any changes to its configuration should be made in `profile_infra.yaml` and propagated via Ansible playbooks from this node to the rest of the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `host.lan`) that uniquely identifies a node on the network. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **SSH** | Secure Shell — the encrypted protocol used for remote terminal access and Ansible communication. |
| **Systemd** | The init system and service manager for Linux; handles starting, stopping, and monitoring services. |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure and manage multiple machines from a single control node. |
| **Drift** | The divergence between *defined* intent (what the operator wants) and *detected* reality (what the machine actually reports). Zero drift means perfect alignment. |
| **Control plane** | The management layer of a system — responsible for orchestration, configuration, and lifecycle decisions rather than direct workload execution. |
| **Orchestrator** | A node or tool that coordinates and automates tasks across other nodes, such as deploying services or running playbooks. |
| **Playbook** | An Ansible YAML file containing a sequence of tasks to automate configuration or deployment across target hosts. |
| **Inventory** | The structured record (`inventory.json`) of all nodes, their endpoints, and hardware specs — the source of truth for variable interpolation. |
| **Raphael** | The homelab's operator-facing web dashboard, served by `raphael-web.service` on port `8090` from `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 02:44 PM EST.*
