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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on the configured port for Ansible playbook execution.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery. No other services are defined, detected, or planned for this node.

### Status & Drift

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web | raphael-web | none |
| Loaded models | (empty) | (empty) | none |

Zero drift across all dimensions. The node's declared intent in `profile_infra.yaml` is a perfect match with machine-observed reality.

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the Ansible control node. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. Playbooks authored on this node target all registered fleet members (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and others). The `profile_infra.yaml` file serves as the single source of truth for node roles, services, and drift tracking.

### Service Management

The `raphael-web` service runs under systemd (or the node's configured init system) as `raphael-web.service` on port `8090`. It is set to `enabled`, meaning it starts automatically on boot. No future services are planned for this node.

### Network Topology

`ai-master` does not expose inference endpoints. Its only network-facing service is the Raphael web UI on port `8090`. All model inference traffic flows through `agx-orin` (port `8080` for llama-server, port `6333` for Qdrant, port `8002` for Raphael RAG) and `maynard-Z170N-Gaming-5` (port `8080` for llama-server). The control plane communicates with these nodes via SSH for orchestration but does not sit in the inference request path.

### Inventory Snapshot

The current inventory snapshot date is `2026-12-03T13:50:21Z`. The schema version is `1.0`. State semantics follow the convention: **defined** = operator-authored intent (authoritative), **detected** = machine-observed reality (read-only, refreshed by discovery), **future** = planned work (excluded from drift calculations).

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Drift** | The difference between what the operator declared should be running (`defined`) and what is actually observed on the machine (`detected`). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.homelab.local`) that uniquely identifies a node on the network. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts first on boot and manages all other services (e.g., `systemd`, `sysvinit`). |
| **Orchestrator** | A system or node that coordinates and automates the configuration and deployment of other machines — here, `ai-master` runs Ansible playbooks against the fleet. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. The core unit of automation in this homelab. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response. The `raphael-rag` service on `agx-orin` implements this. |
| **SSH** | Secure Shell — the protocol used for encrypted remote login and command execution. Ansible uses SSH to reach all managed nodes. |
| **Systemd unit** | A service definition file managed by systemd. `raphael-web.service` is the unit that controls the Raphael web UI process. |
| **Variable interpolation** | The use of `${INVENTORY.node.property}` placeholders in YAML files that resolve to actual values from `inventory.json` at runtime, keeping sensitive or volatile data out of static config. |

---
*Curated by Raphael from Git + RAG on 2026-12-21 02:06 AM EST.*
