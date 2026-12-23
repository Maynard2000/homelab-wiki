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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on its configured port for Ansible playbook execution and remote management.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service serves the operator-facing dashboard UI. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is the orchestration brain, not an inference worker. Model serving is handled by:

- **`agx-orin`** — `llama-server` on port `8080` running `Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf`
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` running `qwen2.5-coder-7b`

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web :8090 | raphael-web :8090 | none |

Zero drift across all dimensions. The node is in a fully converged state.

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is set to `enabled`, ensuring it starts on boot. The service binds to port `8090`.

### Ports

| Port | Service | Direction |
|---|---|---|
| `${INVENTORY.ai-master.ssh_port}` | SSH / Ansible | inbound |
| `8090` | raphael-web | inbound |

Only two ports are in use. SSH handles Ansible orchestration traffic; port `8090` serves the web dashboard. No inference ports (e.g., `8080`) are open on this node.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are executed against the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with the latest snapshot timestamped `2026-12-03T13:50:21Z`.

State semantics follow a three-layer model:

- **[Defined](/glossary#defined)** — operator-authored intent; authoritative
- **[Detected](/glossary#detected)** — machine-observed reality; read-only, refreshed by discovery
- **[Future](/glossary#future)** — planned work; excluded from drift calculations

### Inventory Registration

The node is registered (`registered: true`) in `profile_infra.yaml` under the `ai-master` key. All hardware specs use variable interpolation syntax (`${INVENTORY.ai-master.*}`), meaning the YAML is a template that resolves against `inventory.json` at parse time. This keeps the profile portable across environments while maintaining a single source of truth for live values.

### Relationship to Other Nodes

`ai-master` does not peer with or depend on other nodes for its own operation. It is the *driver* — other nodes are the *driven*. The Raphael web UI on port `8090` likely aggregates status from the fleet, but the node itself runs no inference, no vector database, and no RAG pipeline. Those services (`qdrant` on `6333`, `raphael-rag` on `8002`, `llama-server` on `8080`) are all hosted on `agx-orin`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines using YAML-based playbooks. |
| **Control plane** | The management layer responsible for orchestrating, monitoring, and directing other systems — as opposed to doing the actual work. |
| **Drift** | The difference between what is *defined* (intended state) and what is *detected* (actual state). Zero drift means perfect convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Init system** | The process that starts and manages services on boot (e.g., systemd, SysVinit). |
| **Inventory** | A structured record of all nodes, their endpoints, hardware, roles, and services in the fleet. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute against target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM fetches relevant context from a vector database before generating a response. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The most common init system and service manager on modern Linux distributions. |
| **Variable interpolation** | A templating technique where `${VARIABLE}` placeholders are replaced with actual values at parse time from a data source. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:24 PM EST.*
