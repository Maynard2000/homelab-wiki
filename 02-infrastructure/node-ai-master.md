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

The Raphael web UI is the operator's primary interface to the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service running on this node. No inference engines, vector databases, or RAG services are hosted here — those live on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web` on `:8090` | running on `:8090` | none |
| Models | `[]` (empty) | `[]` (empty) | none |

Zero drift across all dimensions. The node is fully converged — what the operator declared in `profile_infra.yaml` matches what the discovery process observes on the machine.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across the entire fleet. The `profile_infra.yaml` file serves as the single source of truth for node intent — roles, services, hardware specs, and expected state.

### Service Management

The sole service, `raphael-web`, runs as a systemd unit on port `8090`. To manage it:

```bash
sudo systemctl status raphael-web.service
sudo systemctl restart raphael-web.service
```

The service is set to `enabled`, meaning it starts automatically on boot.

### Network Exposure

| What | Port | Protocol |
|---|---|---|
| Raphael Web UI | `8090` | HTTP |
| SSH (management) | `${INVENTORY.ai-master.ssh_port}` | SSH |

Port `8090` is the only application-level port. SSH access is used for Ansible playbook execution and direct administration.

### Relationship to Other Nodes

`ai-master` does not run inference. It orchestrates:

- **`agx-orin`** — runs `qdrant` (`:6333`), `raphael-rag` (`:8002`), and `llama-server` (`:8080`) with Qwen4-35B model
- **`maynard-Z170N-Gaming-5`** — runs `llama-server` (`:8080`) with qwen2.5-coder-7b

The control plane issues commands; the GPU nodes execute. This separation keeps `ai-master` lightweight and avoids resource contention between management tasks and inference workloads.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Meaning |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage machines over SSH. It requires no agent on target nodes. |
| **Control plane** | The node responsible for orchestrating and managing other nodes — issuing commands, tracking state, and enforcing configuration. It does not run workloads itself. |
| **Drift** | The difference between *defined* state (what the operator declared should be true) and *detected* state (what is actually observed on the machine). Zero drift means perfect convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), as opposed to a bare hostname or raw IP. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files (YAML, JSON) rather than manual configuration. |
| **Inventory** | In Ansible, the structured list of managed nodes and their connection details. Here, `inventory.json` holds IPs, ports, and hardware specs for every node. |
| **Orchestrator** | The role that coordinates actions across multiple nodes — deploying services, running playbooks, and maintaining fleet-wide state consistency. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector database before generating a response. Hosted on `agx-orin`, not here. |
| **Systemd** | The init system and service manager on most modern Linux distributions. Services are defined as `.service` unit files and managed via `systemctl`. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. Distinguishes this node from ARM-based nodes like the Jetson AGX Orin (`aarch64`). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 05:22 AM EST.*
