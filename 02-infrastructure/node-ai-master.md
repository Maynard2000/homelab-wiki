# Compute Node: ai-master

## Purpose & Architecture

`ai-master` is the **control plane and Ansible orchestrator** for the homelab. It is a standard x86_64 machine with no GPU accelerator, serving as the central management node that drives configuration, deployment, and service lifecycle across the rest of the fleet. Its sole defined service is `raphael-web`, the web interface layer, running on port 8090.

Unlike the AI inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`), `ai-master` carries no model workloads. Its `loaded_models` list is empty. This is intentional: the node's role is orchestration, not computation. It issues playbooks, manages inventory state, and hosts the Raphael web UI that provides the operator-facing dashboard.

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

Hardware model, RAM, OS, init system, and Docker availability are resolved dynamically from `inventory.json` via variable interpolation in `profile_infra.yaml`. The node has no dedicated GPU — all inference work is offloaded to `agx-orin` (Jetson AGX Orin) and `maynard-Z170N-Gaming-5` (GTX 1080 Ti).

### Service: raphael-web

The single service on this node:

| Property | Value |
|---|---|
| Name | `raphael-web` |
| Port | `8090` |
| Unit | `raphael-web.service` |
| State | enabled / running |

`raphael-web` is the operator-facing web dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### Endpoint & Connectivity

| Property | Value |
|---|---|
| Address | `${INVENTORY.ai-master.ip}` |
| SSH port | `${INVENTORY.ai-master.ssh_port}` |
| FQDN | `${INVENTORY.ai-master.fqdn}` |

All endpoint values resolve from `inventory.json`. The node is registered (`registered: true`) and reachable via SSH for Ansible playbook execution.

### State Semantics

The node follows the homelab's three-state model defined in `profile_infra.yaml`:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are fully aligned. The `future` list is empty for both roles and services, meaning no changes are queued.

## Deployment & Wiring

### Systemd Unit

The service runs as a systemd unit named `raphael-web.service`. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), but the unit naming convention (`*.service`) confirms systemd as the process manager. The unit is set to `enabled`, ensuring it starts on boot.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| `raphael-web` | `8090` | HTTP |

Port 8090 is the only exposed service port. No inference ports (8080, 8002, 6333) are present on this node — those belong to `agx-orin`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are executed against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Relationship to Other Nodes

| Node | Role | Key Services |
|---|---|---|
| `ai-master` | control-plane | raphael-web (`:8090`) |
| `agx-orin` | tier-2-deep-strategist | llama-server (`:8080`), raphael-rag (`:8002`), qdrant (`:6333`) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | llama-server (`:8080`) |

`ai-master` does not host any LLM or vector database services. It orchestrates them remotely via Ansible and provides the web UI for monitoring and interaction.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH, using declarative YAML playbooks. |
| **Control plane** | The management layer of a system — the node responsible for directing, configuring, and monitoring other nodes rather than doing raw computation. |
| **Drift** | The difference between *defined* (intended) state and *detected* (actual) state. Zero drift means everything matches. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator optimized for parallel math, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, and reason about language. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple systems. |
| **Playbook** | An Ansible YAML file defining a set of tasks to execute on target nodes. |
| **RAM** | Random Access Memory — volatile memory used by the CPU for active workloads. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a vector database to ground responses in real data. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access, used by Ansible to reach managed nodes. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages unit files (`*.service`). |
| **Unit** | A systemd resource file describing a service, mount, timer, or other system component. |
| **Vector database** | A specialized database (e.g., Qdrant) optimized for storing and searching high-dimensional embeddings used in AI retrieval tasks. |
| **x86_64** | The 64-bit instruction set architecture used by most desktop and server CPUs (Intel/AMD). |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:12 PM EST.*
