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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable over SSH on its configured port for Ansible playbook execution.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard for the Raphael system. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` by discovery — no drift.

No other services are defined, detected, or planned for this node. Its `future` arrays for both roles and services are empty, indicating no scheduled expansions.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. Model serving is handled by:

- **`agx-orin`** — `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`** — `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Systemd Unit

The `raphael-web.service` unit is managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts automatically on boot. The service binds to port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the launch point for all configuration management. The IaC repository lives at `~/homelab-iac` and the inventory snapshot is maintained at `~/homelab-iac/inventory.json`. Playbooks executed from this node target the full fleet — `agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`, and any other registered nodes.

The `profile_infra.yaml` file serves as the authoritative state document. It uses a `defined` / `detected` / `future` tri-state model:

- **Defined** — operator-authored intent (authoritative)
- **Detected** — machine-observed reality (read-only, refreshed by discovery)
- **Future** — planned work (excluded from drift calculations)

Drift is computed by comparing `defined` against `detected`. For `ai-master`, drift is `none` across all dimensions.

### Network Topology

`ai-master` communicates with the fleet over SSH. It does not expose inference endpoints. The only inbound service port is `8090` for the Raphael web UI. All other nodes' services (ports `6333`, `8002`, `8080`) are local to their respective hosts and are not proxied through `ai-master`.

### Drift Monitoring

The node's status is tracked across three axes:

| Axis | Defined | Detected | Drift |
|---|---|---|---|
| Overall status | `active` | `active` | none |
| Roles | 2 defined | 2 detected | none |
| Services | 1 defined | 1 detected | none |

This clean drift state means the node is operating exactly as declared in `profile_infra.yaml` with no configuration divergence.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to configure machines over SSH. |
| **Control plane** | The management layer of a system responsible for orchestration, configuration, and lifecycle decisions — as opposed to the data plane, which handles actual workloads. |
| **Drift** | The difference between declared intent (`defined`) and observed reality (`detected`). Zero drift means the system matches its specification exactly. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI inference. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate and understand language. |
| **Orchestrator** | A system or node that coordinates and automates the deployment and management of other systems. |
| **RAM** | Random Access Memory — the volatile working memory of a computer. |
| **Raphael** | The operator-facing web dashboard and RAG system for this homelab, hosted on `ai-master` (web UI) and `agx-orin` (RAG backend). |
| **RAG** | Retrieval-Augmented Generation — an AI architecture that combines a language model with a document retrieval system to ground responses in specific knowledge. |
| **SSH** | Secure Shell — a protocol for secure remote login and command execution, used by Ansible to manage fleet nodes. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages service lifecycle via unit files. |
| **Unit** | In systemd, a unit is a configuration file that defines a service, mount, timer, or other system resource. |
| **x86_64** | The 64-bit processor architecture used by most Intel and AMD desktop/server CPUs. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 10:30 AM EST.*
