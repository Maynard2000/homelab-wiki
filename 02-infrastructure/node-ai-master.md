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

The endpoint block is registered (`registered: true`) and resolves dynamically from `inventory.json`. SSH access from the orchestrator context uses the port declared here.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are declared or detected on this node.

### Model Workloads

`loaded_models` is an **empty list**. This is by design: `ai-master` is the orchestration brain, not an inference worker. Model serving is delegated to:

- **`agx-orin`** — runs `llama-server` on port `8080` with `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — runs `llama-server` on port `8080` with `qwen2.5-coder-7b` (active, no drift)

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **defined** — operator-authored intent; authoritative
- **detected** — machine-observed reality; read-only, refreshed by discovery
- **future** — planned work; excluded from drift calculations

### Systemd Unit

The sole service unit is `raphael-web.service`, bound to port `8090`. It is declared `enabled` (starts on boot) and confirmed `running` in the detected state. No additional systemd units, timers, or Docker containers are declared for this node.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP (web UI) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | management access |

### Drift & Health

The node reports **zero drift** across all dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | same | none |
| Services | `raphael-web:8090` | `raphael-web:8090` running | none |

This clean state means the node's declared configuration in `profile_infra.yaml` matches its live runtime exactly. No remediation playbooks are needed.

### Relationship to Other Nodes

`ai-master` does not directly serve inference traffic. Instead, it orchestrates the fleet:

- **`agx-orin`** (`tier-2-deep-strategist`, `edge-ai-worker`) — currently unreachable with drift present; hosts `qdrant` (6333), `raphael-rag` (8002), and `llama-server` (8080)
- **`maynard-Z170N-Gaming-5`** (`tier-1-fast-tactician`, `bare-metal-inference`) — active with no drift; runs `llama-server` (8080) with `qwen2.5-coder-7b`

The `pihole` node is also registered in the inventory but is not managed from `ai-master`'s service declarations.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **Ansible** | An open-source automation tool that uses YAML-based playbooks to configure and manage remote machines over SSH. |
| **Control plane** | The management layer of a system — the part that makes decisions and issues commands, as opposed to the data plane that does the actual work. |
| **Drift** | A mismatch between what is declared (intent) and what is actually running (reality). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, e.g., `ai-master.homelab.local`. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through machine-readable definition files rather than manual processes. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and configuration of other systems. |
| **RAM** | Random Access Memory — the working memory of a computer; capacity determines how many tasks can run simultaneously. |
| **Raphael** | The custom web UI and RAG (Retrieval-Augmented Generation) system built for this homelab, providing the operator dashboard. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a knowledge retrieval system to produce more accurate, grounded answers. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **Systemd** | The default init system and service manager on most modern Linux distributions; manages how services start, stop, and restart. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs, as opposed to

---
*Curated by Raphael from Git + RAG on 2026-12-19 05:36 PM EST.*
