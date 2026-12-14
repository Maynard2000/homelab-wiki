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

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

### Loaded Models

None. The `loaded_models` list is empty. This node does not host any LLM or inference workloads.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the system init system (resolved from inventory). It is configured as `enabled`, meaning it starts on boot. The service listens on port **8090**.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, with the inventory source at `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future). Drift is computed by comparing defined vs. detected.

### Fleet Position

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

`ai-master` sits above the inference tier. It does not serve tokens or embeddings — it ensures the nodes that do are correctly configured, monitored, and kept in sync with declared intent.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | 2 | 2 | none |
| Services | 1 | 1 | none |

Zero drift across all dimensions. The node is fully converged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. |
| **LLM** | Large Language Model — a neural network trained on text, used for generation and reasoning tasks. |
| **RAM** | Random Access Memory — volatile working memory; capacity affects how many models/services can run concurrently. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its blueprint. |
| **Orchestrator** | The node or tool responsible for coordinating configuration and deployment actions across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **Inventory** | A JSON/YAML file listing all managed nodes, their addresses, and metadata. |
| **Systemd** | The default init system and service manager on most modern Linux distributions. |
| **Control Plane** | The management layer that oversees and configures other nodes, as opposed to running primary workloads itself. |
| **Tier-1 / Tier-2** | Inference hierarchy: Tier-1 nodes handle fast, low-latency tasks; Tier-2 nodes handle deeper, more complex reasoning. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:31 PM EST.*
