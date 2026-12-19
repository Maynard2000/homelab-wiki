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

The node is **registered** (`registered: true`) in the inventory, meaning discovery and Ansible can reach it.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, reinforcing its role as a lightweight control plane rather than a workload host.

### Loaded Models

```
loaded_models: []
```

No models are loaded. This is by design — `ai-master` is the brain, not the muscle.

## Deployment & Wiring

### Systemd

The `raphael-web.service` unit is defined as `enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`. No drift exists between the defined and detected service states.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), records what discovery *observed* (detected), and tracks planned changes (future).

### Drift Detection

The state semantics in `profile_infra.yaml` define three layers:

| Layer | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three layers agree: status is `active`, roles match, and the service is running as expected. Drift is **none**.

### Fleet Context

`ai-master` sits alongside these nodes in the fleet:

| Node | Role | Accelerator |
|---|---|---|
| `ai-master` | control-plane, orchestrator | none |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `agx-orin` | tier-2-deep-strategist | Orin (nvgpu) |
| `orin-nano` | registered, edge node | per inventory |
| `pihole` | DNS/network | none |

The architecture follows a hub-and-spoke model: `ai-master` orchestrates, GPU nodes infer, and edge nodes handle specialized tasks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that configures and manages remote machines using declarative YAML "playbooks" — no agent needed on target nodes, just SSH. |
| **Control Plane** | The management layer of a system — the node that decides *what* should run and *where*, rather than doing the heavy lifting itself. |
| **Drift** | The gap between what you *declared* should be true (defined) and what is *actually* true (detected). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.homelab.local`), as opposed to a bare hostname. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, repurposed for AI inference and training workloads. |
| **IaC** | Infrastructure as Code — the practice of managing servers and networks through code files (YAML, JSON) instead of manual configuration. |
| **Orchestrator** | The component or node that coordinates and automates tasks across multiple machines — here, Ansible running from `ai-master`. |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard and retrieval-augmented generation capabilities. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where a language model's response is grounded in documents retrieved from a vector database, reducing hallucinations. |
| **SSH** | Secure Shell — the encrypted protocol used to remotely access and manage machines; Ansible uses SSH to reach every node in the fleet. |
| **Systemd** | The init system and service manager on most modern Linux distributions — it starts, stops, and monitors services (like `raphael-web.service`). |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation made of three capital letters (e.g., GPU, SSH, IaC). |
| **Vector Database** | A specialized database (like Qdrant) that stores embeddings — numerical representations of text — enabling fast semantic similarity search for RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 10:10 AM EST.*
