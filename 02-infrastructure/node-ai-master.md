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

All connection details resolve at runtime from `inventory.json`. The node is fully registered and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with its orchestration-only role. No inference runtimes (llama-server, qdrant, raphael-rag) are deployed here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or vision models.

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`. No drift exists between the defined and detected service states.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future).

### Drift Monitoring

The `state_semantics` block in `profile_infra.yaml` establishes three tiers:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

For `ai-master`, all three tiers agree: status is `active`, roles match, and services are aligned. Drift is `none`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH access is managed via the inventory-resolved port.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by ai-master |
| `orin-nano` | registered | Managed by ai-master |
| `pihole` | DNS | Managed by ai-master |

`ai-master` does not participate in inference routing. It orchestrates deployment and configuration across all registered nodes but delegates all model serving to GPU-equipped workers.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host (e.g., `ai-master.home.local`). |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means the system matches its specification. |
| **Control Plane** | The management layer that orchestrates and configures other nodes, as opposed to the data plane which handles actual workloads. |
| **Ansible Orchestrator** | The node from which Ansible playbooks are executed to configure and manage other machines in the fleet. |
| **systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file — a configuration file that tells systemd how to manage a service, mount, timer, or other system component. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference workloads. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, and reason about language. |
| **RAG** | Retrieval-Augmented Generation — a technique that combines LLM generation with external knowledge retrieval (e.g., from a vector database like Qdrant). |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **aarch64** | The 64-bit ARM processor architecture, used by NVIDIA Jetson devices and other ARM-based hardware. |
| **Playbook** | An Ansible YAML file containing a defined set of tasks to automate configuration on target nodes. |
| **Inventory** | The Ansible inventory — a structured list of all managed nodes with their connection details, groups, and variables. |
| **Variable Interpolation** | Substituting `${VARIABLE}` placeholders in config files with actual values resolved at runtime from a data source like `inventory.json`. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 05:32 AM EST.*
