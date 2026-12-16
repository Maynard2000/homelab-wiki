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

The node is registered (`registered: true`) and reachable. All endpoint values resolve from `inventory.json` at profile-render time.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node. No inference engines, vector databases, or RAG services run here; those are co-located on `agx-orin` (Qdrant on `6333`, Raphael-RAG on `8002`, llama-server on `8080`) and `maynard-Z170N-Gaming-5` (llama-server on `8080`).

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not load or serve any LLM weights. This is a key architectural boundary: the control plane stays lightweight and responsive, never competing for memory or CPU with inference workloads.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`. No future services are planned for this node (`future: []`).

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future). Drift is calculated by comparing defined vs. detected states.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader port landscape:

| Hostname | Service | Port |
|---|---|---|
| `ai-master` | raphael-web | `8090` |
| `agx-orin` | qdrant | `6333` |
| `agx-orin` | raphael-rag | `8002` |
| `agx-orin` | llama-server | `8080` |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` |

`ai-master` occupies port `8090` exclusively. The inference nodes use `8080` for llama-server endpoints, which are accessed by the control plane and RAG pipeline but never hosted on `ai-master` itself.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web (`8090`) | raphael-web (`8090`, running) | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files (like YAML) instead of manual setup. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name for a machine (e.g., `ai-master.homelab.local`), as opposed to a short hostname. |
| **RAG** | **Retrieval-Augmented Generation** — a technique where an LLM pulls in relevant documents from a vector database before answering, improving accuracy. |
| **LLM** | **Large Language Model** — the AI models (like Qwen, Llama) that generate text, hosted on the GPU nodes. |
| **Drift** | The gap between what you *declared* a system should look like (defined) and what it *actually* looks like (detected). Zero drift = perfect alignment. |
| **Control plane** | The management layer that tells other machines what to do, as opposed to the data plane which does the heavy lifting. |
| **Ansible** | An automation tool that SSHes into machines and runs configuration tasks — no agent needed on the target. |
| **Systemd** | The init system and service manager on most modern Linux distros; it starts, stops, and monitors services. |
| **GPU** | **Graphics Processing Unit** — a specialized chip optimized for parallel math, used here for AI inference. |
| **Vector DB** | A database (like Qdrant) that stores embeddings — numerical representations of text — for fast semantic search. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 06:31 AM EST.*
