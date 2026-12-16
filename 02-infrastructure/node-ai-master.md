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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference engines (llama-server, qdrant, raphael-rag) are deployed here; those run on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or vision models.

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined as `enabled`, meaning it starts on boot. Detection confirms it is actively `running` on port `8090`. No drift exists between the defined and detected service state.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), records what discovery finds (detected), and tracks planned changes (future).

### Drift Monitoring

The `state_semantics` in `profile_infra.yaml` establish three layers:

- **Defined**: Operator-authored intent; authoritative.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery.
- **Future**: Planned work; excluded from drift calculations.

For `ai-master`, drift is `none` across all three dimensions — status, roles, and services are fully aligned.

### Network Exposure

| Port | Service | Access |
|---|---|---|
| `8090` | `raphael-web` | Operator dashboard |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Management access |

Only port `8090` is exposed for application traffic. SSH access is managed via the configured SSH port from inventory.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | edge-ai-worker | Orchestrated by ai-master |
| `maynard-Z170N-Gaming-5` | bare-metal-inference | Orchestrated by ai-master |
| `orin-nano` | registered | Orchestrated by ai-master |
| `pihole` | DNS | Orchestrated by ai-master |

`ai-master` does not directly serve inference requests. It manages the lifecycle of services on all other nodes through Ansible playbooks and tracks their state via `profile_infra.yaml`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems via YAML-based playbooks. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and directing other nodes — as opposed to running workloads itself. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a system. Zero drift means everything matches intent. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand language (e.g., Qwen, Llama). |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **RAG** | Retrieval-Augmented Generation — an architecture pattern where an LLM retrieves relevant documents from a vector store before generating a response. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages unit files (services, mounts, timers). |
| **Unit** | In systemd, a unit is a single manageable entity — a service, socket, mount, or timer — defined by a `.service`, `.socket`, etc. file. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 01:59 PM EST.*
