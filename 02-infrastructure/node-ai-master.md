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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

None. The `loaded_models` array is empty. This is by design — `ai-master` is the orchestration brain, not an inference worker. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin, currently unreachable with drift present)

## Deployment & Wiring

### Ansible Orchestration

As the designated `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-state model:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is calculated by comparing `defined` against `detected`. The `future` state is explicitly excluded from drift calculations, allowing planned work to coexist without false positives.

### Systemd Unit

The sole service on `ai-master` is managed via systemd:

- **Unit**: `raphael-web.service`
- **Port**: `8090`
- **State**: `enabled` (starts on boot)

The unit is defined in `profile_infra.yaml` and confirmed running via discovery. No additional systemd units, Docker containers, or cron jobs are declared for this node.

### Network Topology

`ai-master` sits at the center of the fleet's management plane. It communicates with other nodes over SSH using the ports defined in `inventory.json`. Key network relationships:

| Peer | Role | Connection |
|---|---|---|
| `maynard-Z170N-Gaming-5` | inference worker | SSH + API (`:8080`) |
| `agx-orin` | edge AI worker | SSH + API (`:8080`) |
| `pihole` | DNS/network | SSH (managed via IaC) |
| `orin-nano` | edge node | SSH (managed via IaC) |

The Raphael web UI on port `8090` is the operator's entry point for monitoring and interacting with the homelab.

### Drift Status

`ai-master` reports **zero drift**. Both `defined` and `detected` states agree on:

- **Status**: `active`
- **Roles**: `control-plane`, `ansible-orchestrator`
- **Services**: `raphael-web` on `8090`, running

This clean state means no remediation playbooks are needed for this node. Any changes to the fleet should propagate outward from `ai-master` via Ansible, and the next discovery cycle should confirm alignment.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup |
| **SSH** | Secure Shell — encrypted protocol for remote command execution and file transfer between machines |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.home.local`) |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`); drift means something has changed unexpectedly |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like AI inference |
| **RAM** | Random Access Memory — volatile working memory; capacity affects how many models or services a node can run |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage fleets of machines over SSH |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files that define how services start, stop, and restart |
| **API** | Application Programming Interface — a network endpoint that allows programs to communicate; here, `llama-server` exposes an API on port `8080` for model inference |
| **YAML** | Yet Another Markup Language — a human-readable data format used extensively in Ansible, Docker Compose, and homelab configuration files |
| **Control Plane** | The management layer of a system — responsible for orchestration, configuration, and monitoring rather than direct workload execution |
| **Orchestrator** | A system or node that coordinates and automates tasks across other machines (in this case, via Ansible playbooks) |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab; `raphael-web` is its dashboard service |
| **RAG** | Retrie

---
*Curated by Raphael from Git + RAG on 2026-12-18 02:56 AM EST.*
