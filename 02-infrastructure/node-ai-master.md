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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on the configured port for Ansible playbook execution.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service declared in the node's profile. No inference servers, vector databases, or RAG endpoints run here; those are co-located on `agx-orin` (ports `6333`, `8002`, `8080`) and `maynard-Z170N-Gaming-5` (port `8080`).

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is an orchestration node, not a compute node.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative intent document — it defines what each node's roles, services, and hardware should look like, and discovery refreshes the `detected` state for drift comparison.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader port landscape:

| Host | Port | Service |
|---|---|---|
| `ai-master` | `8090` | raphael-web |
| `agx-orin` | `6333` | qdrant |
| `agx-orin` | `8002` | raphael-rag |
| `agx-orin` | `8080` | llama-server |
| `maynard-Z170N` | `8080` | llama-server |

### Drift & State Semantics

The node uses a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

For `ai-master`, all three states align: `active` across the board, with `drift: none`. No future roles or services are planned.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Control plane** | The management layer that orchestrates and coordinates other nodes, as opposed to running workloads directly. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means they match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **RAM** | Random Access Memory — the system's working memory, measured here in gigabytes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a vector database to ground responses in external knowledge. |
| **SSH** | Secure Shell — the protocol used for encrypted remote access to a machine, typically on port 22 (or a custom port). |
| **Systemd** | The init system and service manager for most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file — a configuration file that tells systemd how to manage a specific service, mount, timer, or other resource. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 05:21 PM EST.*
