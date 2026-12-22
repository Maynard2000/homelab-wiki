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

All endpoint values resolve from `inventory.json` at render time. The IaC repo lives at `~/homelab-iac`, with the inventory snapshot dated `2026-12-03T13:50:21Z`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the operator-facing Raphael dashboard — the web UI through which the homelab owner interacts with the fleet. No inference services (`llama-server`, `raphael-rag`, `qdrant`) are defined or detected on this node; those run on `agx-orin` and `maynard-Z170N-Gaming-5`.

### State Semantics

The node follows the homelab's three-state model:

- **Defined** — operator-authored intent in `profile_infra.yaml`; authoritative.
- **[Detected](/glossary#detected)** — machine-observed reality; read-only, refreshed by discovery.
- **[Future](/glossary#future)** — planned work; excluded from drift calculations.

For `ai-master`, defined and detected states are identical across all dimensions: status is `active`, roles are `control-plane` and `ansible-orchestrator`, and the sole service `raphael-web` is enabled and running on port `8090`. The `future` lists are empty — no planned additions.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed via `raphael-web.service`, a systemd unit file. It is set to `enabled` (starts on boot) and confirmed `running` by discovery. The unit binds to port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository (`~/homelab-iac`) contains:

- `profile_infra.yaml` — the declarative node profile with defined/detected/future state
- `inventory.json` — live addresses, specs, and variable interpolation source
- `ARCHITECTURE.md` — high-level architecture documentation

Playbooks target other nodes via SSH using the endpoints defined in `inventory.json`. The `ai-master` node itself is managed through the same mechanism but carries a lighter service footprint.

### Network Topology

```
ai-master (control plane, :8090 raphael-web)
  ├── agx-orin (edge AI, :6333 qdrant, :8002 raphael-rag, :8080 llama-server)
  ├── maynard-Z170N-Gaming-5 (bare-metal inference, :8080 llama-server)
  ├── orin-nano (registered)
  └── pihole (DNS, registered)
```

All inter-node communication flows through SSH. The Raphael web UI on `ai-master:8090` is the primary operator entry point.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` state. The `future` state is explicitly excluded. For `ai-master`, drift is **none** — a clean signal that the node matches its intended configuration exactly. Any future role additions or service changes would appear first in the `future` list before being promoted to `defined`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative config files rather than manual setup |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.home.lan`) |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access and command execution |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, commonly used for AI inference |
| **RAM** | Random Access Memory — volatile working memory; capacity affects how many models/services a node can host |
| **Drift** | Divergence between defined (intended) state and detected (actual) state; zero drift means perfect alignment |
| **Systemd** | The init system and service manager on most modern Linux distributions; manages unit files |
| **Unit** | A systemd unit file — a configuration file that defines how a service starts, stops, and behaves |
| **Ansible** | An agentless automation tool that uses SSH and YAML playbooks to configure and manage remote machines |
| **Playbook** | An Ansible YAML file containing a set of tasks to automate configuration on target nodes |
| **Inventory** | The Ansible (or custom) file listing all managed nodes, their addresses, and connection details |
| **Control Plane** | The management layer that orchestrates and monitors other nodes rather than doing direct workload |
| **Orchestrator** | A system or role that coordinates deployment, configuration, and lifecycle of services across a fleet |
| **Raphael** | The homelab's custom web UI and RAG system — the operator's primary interface to the infrastructure |
| **RAG** | Retrieval-Augmented Generation — an AI pattern that combines a language model with a document retrieval system |
| **LLM** | Large Language Model — the AI models (e.g., Qwen) served by `llama-server` on inference nodes |
| **x86_64** | The 64-bit Intel/AMD architecture — standard desktop/server CPU instruction set |
| **aarch64** | The 64-bit ARM architecture — used by the Jetson AGX Orin and Orin Nano nodes |
| **JSON** | JavaScript Object Notation — a lightweight data format used here for `inventory.json` |
| **YAML** | YAML Ain't Markup Language — a human-readable data format used for `profile_infra.yaml` and playbooks |

---
*Curated by Raphael from Git + RAG on 2026-12-22 02:23 AM EST.*
