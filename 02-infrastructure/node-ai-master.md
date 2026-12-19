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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service declared on this node, reinforcing its role as a lightweight management endpoint rather than a workload host.

### Model Workloads

`loaded_models: []` — no models are loaded. This is by design. Inference is delegated to:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` via `llama-server`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` via `llama-server`

## Deployment & Wiring

### Ansible Orchestration

`ai-master` is the **Ansible orchestrator** — it is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest, using a three-state model:

- **defined** — operator-authored intent (authoritative)
- **detected** — machine-observed reality (read-only, refreshed by discovery)
- **future** — planned work (excluded from drift calculations)

Because `ai-master` is the orchestrator, its own profile is managed by the same playbooks it deploys to other nodes — a bootstrap-then-manage pattern.

### systemd Units

The node runs `raphael-web.service` as a systemd unit (init system resolved from inventory). The service is declared `enabled`, meaning it starts on boot, and is confirmed `running` in detected state. No other systemd units are declared for this node.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

Port `8090` is the sole application-facing port. SSH access is used for Ansible connections and administrative shell access.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 running | none |

Zero drift across all dimensions. The node is fully converged — what the operator intends matches what the machine reports.

### Relationship to Other Nodes

`ai-master` does not participate in the inference tier. It connects to inference nodes to dispatch workloads and consume their APIs, but hosts no models itself. The fleet topology places it as the **north-bound management interface** — the single pane of glass through which the operator interacts with the homelab via the Raphael web UI on port `8090`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote terminal access to a machine |
| **FQDN** | Fully Qualified Domain Name — the complete hostname including domain (e.g., `ai-master.home.lan`) |
| **systemd** | The init system and service manager on most modern Linux distributions; handles starting/stopping services |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage multiple machines from a central orchestrator |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`) — zero drift means perfect convergence |
| **Control plane** | The management layer that coordinates and configures other systems, as opposed to running user workloads |
| **Orchestrator** | The node or tool that initiates and coordinates actions across other nodes |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference |
| **RAM** | Random Access Memory — the working memory of a computer, measured in gigabytes (GB) |
| **Raphael web UI** | The operator-facing dashboard hosted on `ai-master:8090` for monitoring and interacting with the homelab |
| **`profile_infra.yaml`** | The declarative state manifest describing every node's hardware, roles, services, and drift status |
| **`inventory.json`** | The runtime-resolved source of truth for IP addresses, hostnames, and hardware specs across all nodes |
| **x86_64** | The 64-bit processor architecture used by most Intel/AMD desktop and server CPUs |
| **`llama-server`** | A service that hosts and serves large language models for inference, running on the GPU-equipped nodes |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:05 AM EST.*
