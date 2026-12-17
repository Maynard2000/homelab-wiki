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

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference runtimes (`llama-server`, `qdrant`, `raphael-rag`) are deployed here; those are confined to the GPU nodes.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined** — operator-authored intent (authoritative).
- **Detected** — machine-observed reality (read-only, refreshed by discovery).
- **Future** — planned work (excluded from drift calculations).

For `ai-master`, all three states are `active`, and drift is `none`. The `loaded_models` list is empty, confirming no model workloads are assigned.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible orchestrator — it is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file references this inventory via `${INVENTORY.ai-master.*}` variable interpolation, meaning live addresses and specs resolve dynamically rather than being hardcoded.

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, ensuring it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |

This is the sole externally-facing port. No inference ports (`8080` for llama-server, `6333` for Qdrant, `8002` for Raphael RAG) are present on this node.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orchestrated by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Orchestrated by ai-master |
| `orin-nano` | registered node | Orchestrated by ai-master |
| `pihole` | DNS | Orchestrated by ai-master |

`ai-master` does not participate in inference routing or model serving. It is the command center — the node you SSH into to run playbooks, check fleet health, and access the Raphael dashboard at `http://<ai-master-ip>:8090`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control Plane** | The management layer that orchestrates and monitors other nodes without running primary workloads itself. |
| **Drift** | A mismatch between defined intent (what should be) and detected reality (what is). `none` means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **Inventory** | A structured file (`inventory.json`) listing all known hosts, their addresses, and hardware specs. |
| **Orchestrator** | The node or process that coordinates configuration and deployment actions across other nodes. |
| **Playbook** | An Ansible YAML file defining a set of tasks to execute on target hosts. |
| **Raphael** | The homelab's custom web UI and RAG system; `raphael-web` is the dashboard service on this node. |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLMs with external knowledge retrieval. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access to servers. |
| **Systemd** | The init system and service manager for Linux; manages unit files that define how services start/stop. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation of three capital letters (e.g., GPU, SSH). |
| **Variable Interpolation** | Substituting `${VARIABLE}` placeholders with real values at runtime from a data source like `inventory.json`. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 04:46 AM EST.*
