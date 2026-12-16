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

All address and port values resolve at runtime from `inventory.json`. The node is registered (`registered: true`) and reachable.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the Raphael web UI — the operator-facing dashboard for the homelab. It is the only service defined and detected on this node. No future services are planned.

### Model Workloads

`ai-master` has an empty `loaded_models` list. It does not run any LLM or inference workloads. For comparison:

| Node | Model | Port |
|---|---|---|
| `maynard-Z170N-Gaming-5` | `qwen2.5-coder-7b` | `8080` |
| `agx-orin` | `Qwen4-35B-A3B-UD-IQ4_XS` | `8080` |

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The service is confirmed running in the detected state, matching the defined intent.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state document — it defines what each node *should* look like, and discovery refreshes the *detected* state for drift comparison.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | 2 defined | 2 detected | none |
| Services | 1 defined | 1 running | none |

The node is fully converged. No remediation playbooks are needed.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the nodes that do:

- **`agx-orin`** — currently `unreachable` with drift present; runs Qdrant, Raphael-RAG, and llama-server but is not responding to discovery.
- **`maynard-Z170N-Gaming-5`** — active and converged; runs `qwen2.5-coder-7b` as a tier-1 fast tactician.
- **`pihole`** — registered; handles DNS for the network.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control Plane** | The management layer responsible for orchestrating, monitoring, and configuring other nodes — as opposed to running primary workloads. |
| **Drift** | The difference between *defined* intent (what should be true) and *detected* reality (what is actually true). Zero drift means full convergence. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand human language. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and lifecycle of services across multiple machines. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system serving as the operator dashboard for this homelab. |
| **RAG** | Retrieval-Augmented Generation — an AI architecture that combines a language model with a vector database to ground responses in retrieved documents. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to machines. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages services via unit files. |
| **Unit** | A systemd unit file — a configuration file that tells systemd how to start, stop, and manage a service. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 11:33 PM EST.*
