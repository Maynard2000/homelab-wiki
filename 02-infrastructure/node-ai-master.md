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

The endpoint block is registered (`registered: true`) and resolves dynamically from `inventory.json`. SSH access from `ai-master` to the rest of the fleet is the mechanism by which Ansible playbooks are dispatched.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### Systemd

The sole service unit on `ai-master` is `raphael-web.service`, bound to port `8090`. It is configured as `enabled`, meaning it starts on boot via the system's init manager (resolved dynamically from `${INVENTORY.ai-master.init}`).

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like, and discovery refreshes the `detected` state for drift comparison.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader port landscape:

| Hostname | Service | Port |
|---|---|---|
| `ai-master` | `raphael-web` | `8090` |
| `maynard-Z170N-Gaming-5` | `llama-server` | `8080` |
| `agx-orin` | `llama-server` | `8080` |
| `agx-orin` | `raphael-rag` | `8002` |
| `agx-orin` | `qdrant` | `6333` |

`ai-master` does not host any RAG, vector DB, or inference endpoints. Those are co-located on `agx-orin` (currently unreachable, drift present) and `maynard-Z170N-Gaming-5` (active, no drift).

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 running | none |

All three dimensions are in sync. No remediation playbooks are needed for `ai-master` at this time.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to running workloads itself. |
| **Drift** | The difference between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means intent matches reality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`), used for DNS-based addressing. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference and training. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **Init System** | The process that starts services on boot (e.g., `systemd`, `sysvinit`). Resolved dynamically per node. |
| **Playbook** | An Ansible YAML file containing a set of tasks to automate on target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector database before generating a response. |
| **Systemd** | The most common init system and service manager on modern Linux distributions. Units are `.service` files managed by `systemctl`. |
| **Vector DB** | A database optimized for storing and searching high-dimensional embeddings — used by RAG pipelines (e.g., Qdrant on `agx-orin`). |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:53 PM EST.*
