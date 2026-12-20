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

The endpoint is registered (`registered: true`) and reachable. SSH access is the primary remote management channel used by Ansible playbooks originating from this node itself (self-orchestration) and by the operator.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node. No inference engines, vector databases, or RAG services run here; those are deployed to `agx-orin` and `maynard-Z170N-Gaming-5`.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` is not an inference node.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the declarative intent document — it defines what each node *should* look like, and discovery refreshes the `detected` state for drift comparison.

### Drift Detection

The state semantics follow a three-state model:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three states align: `defined: active`, `detected: active`, `future: active`, with `drift: none`. Both roles (`control-plane`, `ansible-orchestrator`) are defined and detected with no divergence. The `raphael-web` service is defined as enabled on port `8090` and detected as running on the same port — a clean match.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

Port `8090` is the sole application-facing port. SSH is the management channel. No other ports are defined or detected.

### Systemd Unit

The `raphael-web.service` unit is the only systemd-managed service declared for this node. It is set to `enabled` (starts on boot) and confirmed `running` at discovery time.

### Inventory Snapshot

The current inventory snapshot timestamp is `2026-12-03T13:50:21Z`. All variable interpolations (`${INVENTORY.ai-master.*}`) resolve at runtime from `inventory.json` — no hardcoded IPs or hostnames appear in `profile_infra.yaml`.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | edge-ai-worker | Inference offload target |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Inference offload target |
| `pihole` | DNS | Network service |

`ai-master` does not directly serve inference requests. It orchestrates the nodes that do. The Raphael web UI on port `8090` provides the operator interface to monitor and manage the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to drive changes across multiple machines over SSH. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and directing other nodes. It does not perform data-plane work (like inference) itself. |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means the node matches its declared configuration exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), as opposed to a bare hostname. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled configuration files rather than manual setup. |
| **Inventory** | In Ansible, the structured list of managed nodes and their connection details. Here, `inventory.json` holds live addresses and specs. |
| **Orchestrator** | The component that initiates and coordinates automated tasks across multiple machines. `ai-master` fulfills this role via Ansible. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model is given relevant context from a vector database before generating a response. The RAG service runs on `agx-orin`, not here. |
| **Systemd** | The init system and service manager for most modern Linux distributions. Manages service lifecycle (start, stop, enable on boot). |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word (e.g., IaC, RAG, FQDN). |
| **Variable Interpolation** | The substitution of `${VARIABLE}` placeholders with actual values at runtime. Used throughout `profile_infra.yaml` to keep configs DRY and environment-agnostic. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:41 PM EST.*
