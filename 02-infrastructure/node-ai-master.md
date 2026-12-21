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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH for Ansible playbook execution and serves the Raphael web UI on a dedicated port.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the primary UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No future services are planned for this node.

### State Semantics

The node's status block follows the homelab's three-state model:

- **Defined**: `active` — operator-authored intent.
- **Detected**: `active` — machine-observed reality, refreshed by discovery.
- **Future**: `active` — planned state (no changes).
- **Drift**: `none` — all three states agree.

The `loaded_models` list is empty, confirming this node carries no LLM or inference workloads.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and others) via SSH.

The `profile_infra.yaml` file serves as the single source of truth for node intent. It uses a `schema_version: '1.0'` format with an `inventory_snapshot` timestamp (`2026-12-03T13:50:21Z`) to track when the last inventory sync occurred. Variable interpolation (`${INVENTORY.<node>.<key>}`) keeps hardware specs and endpoints DRY — actual values live in `inventory.json`, not in the profile.

### Service Wiring

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) on port `8090`. It is set to `enabled` state, meaning it starts on boot. Discovery confirms it is currently `running`. No reverse proxy or additional port mappings are defined for this node in the current profile.

### Fleet Position

`ai-master` sits at the top of the orchestration hierarchy. It does not participate in the inference tier structure:

| Node | Role | GPU |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |

Inference requests are routed to the GPU nodes. `ai-master` handles configuration management, service deployment, and the Raphael dashboard — it is the brain, not the muscle.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via SSH. Playbooks are written in YAML and executed from a control node. |
| **Control plane** | The node responsible for orchestrating and managing other nodes, rather than running workloads itself. |
| **Drift** | A mismatch between defined intent (what the operator wants) and detected reality (what the machine is actually doing). `none` means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — the AI models (e.g., Qwen, Llama) served by the inference nodes. |
| **Orchestrator** | The role of coordinating deployment, configuration, and lifecycle across multiple machines. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target nodes. |
| **Raphael** | The custom web UI and RAG system built for this homelab, serving as the operator dashboard. |
| **RAG** | Retrieval-Augmented Generation — a technique combining LLMs with external knowledge retrieval (served by `raphael-rag` on `agx-orin`). |
| **SSH** | Secure Shell — the encrypted protocol used for remote command execution and file transfer between nodes. |
| **systemd** | The init system and service manager for Linux. Units like `raphael-web.service` are managed by systemd. |
| **Tier-1 / Tier-2** | The homelab's inference hierarchy: Tier-1 nodes handle fast, tactical queries; Tier-2 nodes handle deeper strategic reasoning. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 04:22 PM EST.*
