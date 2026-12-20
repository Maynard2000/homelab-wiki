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

This is the operator-facing web dashboard for the Raphael system. It is the only service on this node — no inference servers, no vector databases, no RAG endpoints. Those live on the worker nodes.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |
| Models | (empty) | (empty) | none |

Zero drift across all dimensions. The node is fully converged.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target the other fleet members over SSH using the ports and addresses defined in inventory.

The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative state document. It captures three state dimensions per node:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

### Service Management

The `raphael-web` service runs as a systemd unit (`raphael-web.service`) on port `8090`. It is set to `enabled`, meaning it starts on boot. The service is detected as `running`, confirming healthy operation.

### Network Topology

`ai-master` sits at the center of the fleet's management plane. It does not expose inference endpoints. Its only network-facing service is the Raphael web UI on port `8090`. All other traffic is outbound — SSH connections to worker nodes for Ansible playbook execution and discovery.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. This is the last time discovery ran and refreshed detected state across the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to SSH into remote machines and execute tasks. |
| **Control plane** | The node responsible for orchestrating and managing other nodes, rather than running workloads itself. |
| **Drift** | The difference between defined intent (what should be) and detected reality (what is). Zero drift means perfect convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of other systems. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents before generating a response. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing remote machines. |
| **systemd** | The default init system and service manager on most modern Linux distributions. Manages system services and their lifecycle. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., RAM, GPU, SSH). |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format commonly used for configuration files. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 11:24 AM EST.*
