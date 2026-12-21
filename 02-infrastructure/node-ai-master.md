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

All address fields resolve at render time from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here; those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web` on `:8090` | `raphael-web` running | none |
| Models | `[]` (empty) | `[]` (empty) | none |

Zero drift across all dimensions. The node is fully converged.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** — the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Playbooks target other nodes via SSH using the addresses and ports defined in `inventory.json`. `ai-master` itself is not typically a playbook target for service deployment — it is the source.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH (Ansible) | TCP |
| `8090` | `raphael-web` | HTTP |

Only two ports need to be reachable for normal operation: the SSH port for Ansible orchestration and port `8090` for the Raphael web dashboard.

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved dynamically from inventory). It is set to `enabled`, ensuring it starts on boot. No other systemd units are defined for this node in `profile_infra.yaml`.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Managed by `ai-master` |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Managed by `ai-master` |
| `pihole` | DNS | Managed by `ai-master` |

`ai-master` does not participate in inference. It orchestrates the nodes that do.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines via SSH. Playbooks are written in YAML and pushed from a control node. |
| **Control plane** | The management layer of a system — the node or set of nodes responsible for orchestration, configuration, and lifecycle management rather than direct workload execution. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including domain and top-level domain (e.g., `ai-master.homelab.local`). |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts and manages services on boot (e.g., `systemd`, `sysvinit`). Resolved dynamically from inventory. |
| **Orchestrator** | A node or tool that coordinates and automates tasks across multiple machines — in this case, Ansible running from `ai-master`. |
| **Playbook** | An Ansible file (YAML) that defines a set of tasks to execute on target nodes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector database before generating a response. Hosted on `agx-orin`, not here. |
| **SSH** | Secure Shell — the protocol used for encrypted remote access. Ansible uses SSH to communicate with managed nodes. |
| **Systemd unit** | A service definition file managed by `systemd`. Named with a `.service` suffix (e.g., `raphael-web.service`). |
| **Variable interpolation** | The use of `${INVENTORY.node.field}` placeholders in YAML that are resolved at render time from `inventory.json`, keeping sensitive or environment-specific values out of committed files. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 07:39 PM EST.*
