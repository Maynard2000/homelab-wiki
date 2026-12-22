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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on its configured port and is the origin point for Ansible playbook execution against the rest of the fleet.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The **Raphael Web UI** is the operator-facing dashboard served on port `8090`. It is the only service defined and detected on this node. There are no future services planned.

### Loaded Models

None. The `loaded_models` list is explicitly empty. This node does not run any LLM or inference workloads.

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with state `enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the designated `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative intent document, with an inventory snapshot timestamped `2026-12-03T13:50:21Z`.

### Port Map

| Port | Service | Protocol |
|---|---|---|
| `8090` | `raphael-web` | HTTP |
| `${INVENTORY.ai-master.ssh_port}` | SSH | TCP |

### Drift Monitoring

The state semantics follow a three-tier model:

- **Defined**: Operator-authored intent; authoritative.
- **Detected**: Machine-observed reality; read-only, refreshed by discovery.
- **Future**: Planned work; excluded from drift calculations.

For `ai-master`, all three tiers align — `defined: active`, `detected: active`, `future: active` — yielding `drift: none`. No corrective action is required.

### Relationship to Other Nodes

| Node | Role | Relationship |
|---|---|---|
| `agx-orin` | `tier-2-deep-strategist`, `edge-ai-worker` | Managed by `ai-master` |
| `maynard-Z170N-Gaming-5` | `tier-1-fast-tactician`, `bare-metal-inference` | Managed by `ai-master` |
| `orin-nano` | registered | Managed by `ai-master` |
| `pihole` | registered | Managed by `ai-master` |

`ai-master` does not participate in inference routing or model serving. It is purely the command-and-control layer.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. |
| **Drift** | The divergence between defined (intended) state and detected (actual) state on a node. Zero drift means intent matches reality. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name resolving to a specific host (e.g., `ai-master.lan`). |
| **GPU** | Graphics Processing Unit — a hardware accelerator used for parallel computation, commonly for AI inference. |
| **HTTP** | HyperText Transfer Protocol — the foundation of data communication for the web. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand language. |
| **RAM** | Random Access Memory — volatile memory used by a machine for active processes. |
| **Raphael** | The operator-facing web dashboard and RAG system for this homelab, served via `raphael-web.service`. |
| **SSH** | Secure Shell — a protocol for secure remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages unit files for services. |
| **TCP** | Transmission Control Protocol — a core protocol providing reliable, ordered communication between networked devices. |
| **Unit** | In systemd, a unit is a file that defines a service, mount, timer, or other system resource. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 04:25 AM EST.*
