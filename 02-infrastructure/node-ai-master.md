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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node drive configuration across all registered fleet members. The `profile_infra.yaml` file serves as the declarative state manifest, capturing defined intent, detected reality, and future plans for every node.

### State Semantics

The homelab uses a three-state model across all nodes:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. For `ai-master`, drift is **none** — intent and reality are in sync.

### Service Management

The `raphael-web.service` is managed via systemd (init system resolved from inventory). It listens on port **8090** and is enabled at boot. No additional ports, reverse-proxy rules, or container bindings are declared for this node in the canonical files.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the tiered inference architecture (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs `maynard-Z170N-Gaming-5` and `agx-orin` respectively. Its role is purely operational — pushing configuration, monitoring drift, and serving the Raphael dashboard to the operator.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled files rather than manual configuration |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`) |
| **Drift** | The divergence between defined intent (`defined` state) and observed reality (`detected` state); zero drift means perfect alignment |
| **Control Plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to running workloads |
| **Ansible Orchestrator** | The node that runs Ansible playbooks to automate configuration across the fleet |
| **Systemd** | The init system and service manager for Linux; handles starting, stopping, and enabling services at boot |
| **GPU / Accelerator** | A specialized processor for parallel computation (AI inference, graphics); `ai-master` has none |
| **Tier-1 / Tier-2** | Inference hierarchy roles — Tier-1 is fast tactical inference, Tier-2 is deeper strategic reasoning |
| **Raphael** | The homelab's operator-facing web dashboard and knowledge system, served from `ai-master` on port 8090 |
| **`profile_infra.yaml`** | The canonical declarative manifest describing every node's hardware, roles, services, and drift status |
| **`inventory.json`** | The runtime source of truth for live addresses, specs, and credentials; interpolated into YAML via `${INVENTORY.*}` syntax |
| **Registered** | A flag indicating whether a node is actively tracked in the fleet; `ai-master` is `registered: true` |

---
*Curated by Raphael from Git + RAG on 2026-12-18 06:38 PM EST.*
