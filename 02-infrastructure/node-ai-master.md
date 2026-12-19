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

This is the Raphael web dashboard — the operator's primary interface for monitoring the homelab fleet, querying RAG knowledge, and interacting with the AI stack. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No future services are planned.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. Playbooks target the other registered nodes in the fleet, pushing configuration, managing systemd units, and ensuring service state matches defined intent.

The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest. It uses a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### systemd Units

The node uses the init system specified in `${INVENTORY.ai-master.init}`. The single managed unit is:

- **`raphael-web.service`** — serves the Raphael dashboard on port `8090`, configured as `enabled` (starts on boot).

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the only application-level port. SSH access uses the port defined in inventory. No other services, containers, or listeners are declared.

### Fleet Position

`ai-master` sits at the top of the management hierarchy. It does not participate in the inference tier structure (`tier-1-fast-tactician`, `tier-2-deep-strategist`) that governs `maynard-Z170N-Gaming-5` and `agx-orin` respectively. Its role is purely operational — it manages, it does not compute.

### Inventory Snapshot

The current inventory snapshot date is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve against this snapshot.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model's response is grounded in retrieved documents from a vector store, reducing hallucination. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.home.local`) that uniquely identifies a host on the network. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages which services start on boot and monitors their runtime state. |
| **Drift** | The divergence between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **Defined / Detected / Future** | The three-state model used in `profile_infra.yaml`: *defined* is operator intent, *detected* is observed reality, *future* is planned work excluded from drift calculations. |
| **Control plane** | The management layer of a system — responsible for orchestration, configuration, and lifecycle management rather than direct workload execution. |
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage fleets of machines over SSH. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The structured record (here, `inventory.json`) of all nodes, their addresses, hardware specs, and connection details. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. `ai-master` has none. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **HTTP** | Hypertext Transfer Protocol — the foundation of data communication on the web, used here by `raphael-web` on port `8090`. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 07:49 AM EST.*
