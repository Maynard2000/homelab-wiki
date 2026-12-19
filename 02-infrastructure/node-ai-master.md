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

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard for the Raphael system. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state — no drift.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal; compute-heavy services (LLM inference, vector databases, RAG pipelines) are deployed on the inference nodes instead.

### Loaded Models

```
loaded_models: []
```

This node hosts zero models. It is not an inference target.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The `iac_repo` is located at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. All node profiles, role definitions, and service declarations in `profile_infra.yaml` reference this inventory for live values.

The orchestration flow is:

1. **Inventory resolution** — `inventory.json` provides IPs, SSH ports, FQDNs, hardware specs, and service port mappings for every node.
2. **Profile declaration** — `profile_infra.yaml` defines roles, services, and expected state for each node using `${INVENTORY.<node>.<key>}` interpolation.
3. **Playbook execution** — Ansible runs from `ai-master` against target nodes, applying configuration defined in the IaC repo.
4. **Drift detection** — The `defined` vs. `detected` state comparison in `profile_infra.yaml` surfaces any divergence between intent and reality.

### Systemd

The sole service unit on this node is:

- **`raphael-web.service`** — listens on port `8090`, state `enabled` (starts on boot), confirmed `running`.

No other systemd units are managed or detected on `ai-master`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (dashboard) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

### Playbook & Repo Layout

| Path | Purpose |
|---|---|
| `~/homelab-iac/` | IaC repo root |
| `~/homelab-iac/inventory.json` | Live node inventory |
| `~/homelab-iac/profile_infra.yaml` | Node profiles & state |
| `~/homelab-iac/ARCHITECTURE.md` | Architecture reference |

The `ARCHITECTURE.md` file references `DIR-008` as the directory identifier for the IaC repo. Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml` — no hardcoded IPs in playbooks.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 running | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage multiple machines from a central control node. |
| **Control plane** | The management layer of a system — the node or set of nodes responsible for orchestrating, configuring, and monitoring other nodes rather than running primary workloads. |
| **Drift** | A mismatch between the *defined* (intended) state of a system and its *detected* (actual) state. Zero drift means everything matches the plan. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`), as opposed to a short hostname. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI/ML inference workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure (servers, services, networks) through machine-readable definition files rather than manual processes. |
| **Inventory** | In Ansible, a structured file (JSON, YAML, or INI) that lists all managed nodes and their connection details (IPs, ports, credentials). |
| **Orchestrator** | A system or node that coordinates and automates the deployment, configuration, and lifecycle management of other systems. |
| **Playbook** | An Ansible-specific file (YAML) that defines a set of tasks to be executed against target nodes — the unit of automation. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model's responses are grounded in retrieved documents from a vector database, improving accuracy and reducing hallucination. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over a network. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages system startup, services, and processes via unit files. |
| **Unit** | In systemd, a unit file defines a service, mount, timer, or other system resource. `raphael-web.service` is a service unit. |
| **x86_64** | The

---
*Curated by Raphael from Git + RAG on 2026-12-18 09:40 PM EST.*
