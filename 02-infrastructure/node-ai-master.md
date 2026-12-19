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

The node is registered (`registered: true`) and reachable. All endpoint values resolve at runtime from `inventory.json`, keeping the IaC repo portable across network changes.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state, with zero drift.

No other services (no `llama-server`, no `qdrant`, no `raphael-rag`) are defined or detected on this node. Those services live on the inference nodes (`agx-orin`, `maynard-Z170N-Gaming-5`).

### State Semantics

The node's status block follows the homelab's three-state model:

| State | Value | Meaning |
|---|---|---|
| `defined` | `active` | Operator-authored intent |
| `detected` | `active` | Machine-observed reality |
| `future` | `active` | Planned state |
| `drift` | `none` | No divergence |

Because `defined` and `detected` match across all dimensions — status, roles, and services — `ai-master` is fully converged. No remediation playbooks are needed.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** for the entire fleet. The IaC repository lives at `~/homelab-iac`, with `profile_infra.yaml` as the authoritative node-state manifest and `inventory.json` as the source of truth for live addresses and specs. Playbooks authored on `ai-master` drive configuration across all registered nodes.

The inventory snapshot timestamp (`2026-12-03T13:50:21Z`) indicates the last full discovery pass. The `state_semantics` block in `profile_infra.yaml` enforces that `defined` is authoritative, `detected` is read-only (refreshed by discovery), and `future` is excluded from drift calculations.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in `inventory.json`.

### Systemd

The single service unit is `raphael-web.service`, managed by the system's init system (resolved dynamically via `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, ensuring it starts on boot.

### Playbook Targets

As the Ansible orchestrator, `ai-master` does not run inference or vector-store playbooks locally. Instead, it targets:

- **`agx-orin`** — currently `unreachable` with drift `present`; defined roles include `tier-2-deep-strategist` and `edge-ai-worker`, with services `qdrant` (6333), `raphael-rag` (8002), and `llama-server` (8080).
- **`maynard-Z170N-Gaming-5`** — active with no drift; runs `llama-server` (8080) with model `qwen2.5-coder-7b`.
- **`orin-nano`** — registered; hardware specs resolve dynamically.
- **`pihole`** — registered; DNS management node.

### Architecture Reference

Per `ARCHITECTURE.md`, live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`. The node's hardware model is referenced as `${INVENTORY.ai-master.hardware}`, keeping the YAML portable.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **FQDN** | Fully Qualified Domain Name — the complete domain name identifying a specific host |
| **Drift** | Divergence between defined (intended) state and detected (actual) state on a node |
| **Ansible** | Automation tool that pushes configuration and playbooks to remote nodes over SSH |
| **Playbook** | A scripted set of tasks Ansible executes against target nodes |
| **Inventory** | A structured file (`inventory.json`) listing all nodes, their addresses, and specs |
| **Systemd** | The init system and service manager on modern Linux; manages unit files like `raphael-web.service` |
| **Unit** | A systemd-managed service definition (e.g., `raphael-web.service`) |
| **x86_64** | 64-bit processor architecture used by most Intel/AMD desktop and server CPUs |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel compute, used here for AI inference |
| **Raphael** | The homelab's operator-facing web dashboard, served on port 8090 from `ai-master` |
| **LLM** | Large Language Model — AI model for text generation, served via `llama-server` on inference nodes |
| **Vector Store** | Database optimized for storing and searching high-dimensional embeddings (e.g., Qdrant) |
| **Converged** | A node where defined intent and detected reality are in perfect alignment (zero drift) |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:16 AM EST.*
