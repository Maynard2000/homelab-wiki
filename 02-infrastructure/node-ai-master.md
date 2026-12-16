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

All endpoint values are resolved at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is the orchestration brain, not an inference worker.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — Operator-authored intent; authoritative.
- **detected** — Machine-observed reality; read-only, refreshed by discovery.
- **future** — Planned work; excluded from drift calculations.

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is **none** across all dimensions.

### Systemd

The single service unit is `raphael-web.service`, managed by the node's init system (resolved dynamically from inventory). The unit is set to `enabled`, meaning it starts on boot. Port `8090` is the sole externally-facing port on this node.

### Network Exposure

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (management) |

No inference ports (e.g., `8080` for llama-server) are open on `ai-master`. Those are bound to the GPU nodes.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | Orchestrated by ai-master |
| `agx-orin` | tier-2-deep-strategist | Orchestrated by ai-master |
| `orin-nano` | registered | Orchestrated by ai-master |
| `pihole` | DNS | Orchestrated by ai-master |

`ai-master` does not appear as a target of any other node's roles. It is the top of the management hierarchy.

### Playbook Considerations

When writing or modifying playbooks that target `ai-master`:

- Only `raphael-web.service` should be managed on this node.
- Do not deploy inference runtimes (llama-server, qdrant, raphael-rag) here — those belong to `agx-orin` and `maynard-Z170N-Gaming-5`.
- The node's `future` roles and services lists are both empty, so no upcoming work is planned that would change its footprint.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.home.lan`) that uniquely identifies a host on the network. |
| **Drift** | The difference between *defined* intent (what should be) and *detected* reality (what is). Zero drift means the system matches its specification. |
| **Orchestrator** | The node or process that issues commands and playbooks to other machines, coordinating fleet-wide configuration. |
| **Control Plane** | The management layer responsible for directing, monitoring, and configuring other nodes — as opposed to the data plane, which handles actual workloads. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files (services, timers, mounts). |
| **Unit** | A systemd-managed resource defined by a `.service`, `.timer`, or `.mount` file. |
| **Playbook** | An Ansible YAML file containing a list of tasks or roles to execute on target nodes. |
| **Inventory** | The structured list of all managed nodes, their addresses, credentials, and variables — here stored in `inventory.json`. |
| **Raphael** | The operator-facing web UI and RAG system for this homelab; `raphael-web` is its dashboard service on port `8090`. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents before generating a response, improving accuracy. |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel workloads like AI inference. `ai-master` has none. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |
| **Schema Version** | A version tag on a configuration file indicating its structural format, enabling backward-compatible parsing. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 08:01 AM EST.*
