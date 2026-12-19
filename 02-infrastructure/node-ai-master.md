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

This is the Raphael web UI — the operator-facing dashboard for interacting with the homelab's AI stack. It is the only service on this node; no inference engines, vector databases, or RAG services run here. Those are distributed to the GPU nodes:

- **`agx-orin`** hosts `qdrant` (port `6333`), `raphael-rag` (port `8002`), and `llama-server` (port `8080`).
- **`maynard-Z170N-Gaming-5`** hosts `llama-server` (port `8080`) serving `qwen2.5-coder-7b`.

### Status & Drift

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web` | `raphael-web` running | none |
| Models | `[]` (empty) | `[]` (empty) | none |

Zero drift across all dimensions. The node is fully converged — what the operator declared is exactly what the machine reports.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node's roles, services, and hardware should look like, and discovery refreshes the `detected` state for drift comparison.

### Service Management

The `raphael-web` service is managed via systemd (`raphael-web.service`) and configured as `enabled`, meaning it starts on boot. It listens on port `8090`. No other systemd units or Docker containers are declared for this node.

### Network Topology

`ai-master` communicates with the fleet over SSH using the ports defined per-node in `inventory.json`. As the orchestrator, it initiates connections outward to all managed nodes. No inbound service traffic beyond `raphael-web` on port `8090` is expected.

### Playbook & Inventory Flow

1. **Inventory source**: `~/homelab-iac/inventory.json` — single source of truth for IPs, SSH ports, FQDNs, and hardware specs.
2. **State manifest**: `profile_infra.yaml` — declares `defined` intent, records `detected` reality, and tracks `future` plans.
3. **Drift detection**: Compares `defined` vs `detected` across status, roles, and services. `future` items are excluded from drift calculations.
4. **Execution**: Ansible playbooks run from `ai-master` against target nodes using SSH credentials from inventory.

The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) indicates the last full discovery pass.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The node responsible for orchestrating and managing other nodes, rather than running workloads itself. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, especially AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a vector database to ground responses in retrieved documents. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files for services. |
| **Unit** | In systemd, a unit file defines a service, mount, timer, or other system resource. `raphael-web.service` is a service unit. |
| **Variable interpolation** | Substituting `${INVENTORY.node.key}` placeholders with actual values from `inventory.json` at parse time. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:25 PM EST.*
