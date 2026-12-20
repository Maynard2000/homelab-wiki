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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with zero drift.

No other services are defined, detected, or planned for this node. Its service footprint is intentionally minimal: the control plane should be lean and stable.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or inference workloads. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` on port `8080`
- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (currently unreachable, drift present)

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`). It is declared `enabled` in the infrastructure profile, meaning it starts on boot. Detection confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued to the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state document, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-state model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Network Exposure

The only exposed port is `8090` for the Raphael web UI. No inference ports, no database ports, no vector store ports. This keeps the attack surface and resource contention minimal on the control plane.

### Drift Status

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 | none |

Zero drift across all dimensions. The node is in a clean, converged state.

### Relationship to Other Nodes

`ai-master` does not directly serve data to end users or inference clients. Instead, it:

1. **Orchestrates** configuration across `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, and `pihole`
2. **Hosts** the Raphael web dashboard on port `8090` for operator interaction
3. **Tracks** infrastructure state via `profile_infra.yaml` and `inventory.json`

The Raphael RAG service (`raphael-rag`, port `8002`) and vector store (`qdrant`, port `6333`) run on `agx-orin`, not on `ai-master`. The web UI on `ai-master` likely proxies or connects to those services remotely.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **LLM** | Large Language Model — AI models that generate text, code, or reasoning |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in external documents before answering |
| **Drift** | The gap between what you *intended* a system to look like (defined) and what it *actually* looks like (detected) |
| **Orchestrator** | A node or tool that automates configuration and deployment across multiple machines |
| **Control Plane** | The management layer that directs other nodes, as opposed to doing raw compute work |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages how services start, stop, and restart |
| **Playbook** | An Ansible file containing a list of tasks to automate on remote machines |
| **Inventory** | A JSON or YAML file listing all managed hosts and their connection details |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel computation, commonly used for AI inference |
| **Vector Store** | A database optimized for storing and searching embeddings (numerical representations of text), used in RAG pipelines |

---
*Curated by Raphael from Git + RAG on 2026-12-20 12:39 AM EST.*
