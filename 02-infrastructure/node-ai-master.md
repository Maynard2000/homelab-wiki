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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in intent and confirmed `running` in detection, with no drift.

### Loaded Models

None. The `loaded_models` array is empty. This node does not serve any LLM or inference workload.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The init system is resolved dynamically from inventory (`${INVENTORY.ai-master.init}`), consistent with the rest of the fleet.

### Ansible Orchestration

As the designated `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), records what discovery finds (detected), and tracks planned changes (future).

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (operator UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (management) |

No outbound inference ports are defined. The node communicates with other fleet nodes via [SSH](/glossary#ssh) for Ansible-driven configuration.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

The node is fully aligned. No remediation playbooks are needed.

### Relationship to Other Nodes

| Node | Role | Relationship to ai-master |
|---|---|---|
| `agx-orin` | tier-2-deep-strategist | Managed via Ansible; currently unreachable (drift: present) |
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | Managed via Ansible; active, running `qwen2.5-coder-7b` |
| `orin-nano` | registered | Managed via Ansible |
| `pihole` | registered | Managed via Ansible |

`ai-master` does not directly serve traffic to these nodes — it configures and monitors them. Inference requests flow directly to the GPU nodes' `llama-server` endpoints.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote machines using declarative YAML playbooks. |
| **Control plane** | The management layer responsible for orchestrating, configuring, and monitoring other nodes — as opposed to running workloads itself. |
| **Drift** | A mismatch between *defined* intent (what the operator declared) and *detected* reality (what the machine actually reports). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, used here for AI inference acceleration. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **LLM** | Large Language Model — an AI model trained on text data to generate, summarize, and reason about language. |
| **Orchestrator** | The component or node that coordinates and automates actions across multiple systems. |
| **Playbook** | An Ansible YAML file defining a sequence of tasks to automate on target nodes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM is given access to external knowledge (e.g., a vector database) to improve answer accuracy. |
| **SSH** | Secure Shell — a cryptographic network protocol for remote terminal access to machines. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files that define how services start, stop, and restart. |
| **Unit** | A systemd unit file — a configuration file that tells systemd how to manage a service, mount, timer, or other system component. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |

---
*Curated by Raphael from Git + RAG on 2026-12-13 11:39 PM EST.*
