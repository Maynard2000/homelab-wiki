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

The node is registered (`registered: true`) and reachable. All connection details resolve from `inventory.json` at runtime.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is managed as a systemd unit (`raphael-web.service`) and is the only service declared on this node. No inference engines, vector databases, or RAG services run here; those are co-located on `agx-orin` (Qdrant on `6333`, Raphael-RAG on `8002`, llama-server on `8080`) and `maynard-Z170N-Gaming-5` (llama-server on `8080`).

### Loaded Models

None. The `loaded_models` list is explicitly empty. This is by design — `ai-master` is an orchestration node, not a compute node.

## Deployment & Wiring

### Systemd

The sole service on `ai-master` is `raphael-web.service`, bound to port **8090**. It is declared as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No drift exists between intent and reality.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file uses `${INVENTORY.ai-master.*}` variable interpolation to pull live addresses and specs at playbook execution time.

### Port Map (Fleet Context)

For reference, here is how `ai-master` fits into the broader service topology:

| Host | Service | Port |
|---|---|---|
| `ai-master` | raphael-web | `8090` |
| `agx-orin` | qdrant | `6333` |
| `agx-orin` | raphael-rag | `8002` |
| `agx-orin` | llama-server | `8080` |
| `maynard-Z170N-Gaming-5` | llama-server | `8080` |

`ai-master` does not share ports with inference nodes. Its only exposed service is the web dashboard on `8090`.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web | raphael-web (running) | none |

All three dimensions are clean. No future roles or services are planned for this node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files and automation scripts rather than manual setup. |
| **RAM** | Random Access Memory — the working memory a machine uses to run processes. |
| **SSH** | Secure Shell — the encrypted protocol used to remotely log into and manage a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model pulls in external knowledge (from a vector database) before answering. |
| **Drift** | The gap between what you *declared* a system should look like (defined) and what it *actually* looks like (detected). Zero drift means perfect alignment. |
| **systemd** | The init system and service manager on most modern Linux distributions — it starts, stops, and monitors services. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a single control node. |
| **Orchestrator** | A node or tool that coordinates and directs work across other machines — in this case, `ai-master` runs Ansible playbooks against the fleet. |
| **Control plane** | The management layer of a system — responsible for configuration, deployment, and lifecycle decisions, as opposed to the data plane which handles actual workloads. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs. |
| **aarch64** | The 64-bit ARM instruction set architecture, used by devices like the NVIDIA Jetson AGX Orin. |
| **Vector database** | A database optimized for storing and searching high-dimensional embeddings — used in RAG pipelines to find relevant context. Qdrant is the vector DB in this homelab. |
| **llama-server** | A lightweight HTTP server that hosts and serves local LLMs (large language models) for inference. |
| **inventory.json** | The central file that stores live connection details (IPs, ports, specs) for every node in the homelab, referenced by `profile_infra.yaml`. |
| **profile_infra.yaml** | The declarative infrastructure profile that defines each node's roles, services, hardware specs, and expected state — the single source of truth for drift detection. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:51 PM EST.*
