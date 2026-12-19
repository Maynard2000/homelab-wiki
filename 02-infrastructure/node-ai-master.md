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

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined or detected on this node.

### Loaded Models

```
loaded_models: []
```

The empty model list confirms `ai-master` does not host any LLM or inference workloads. Model serving is delegated entirely to:

- **`agx-orin`** — `llama-server` on port `8080` (Qwen4-35B-A3B-UD-IQ4_XS)
- **`maynard-Z170N-Gaming-5`** — `llama-server` on port `8080` (qwen2.5-coder-7b)

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the node's init system (resolved from `${INVENTORY.ai-master.init}`). The unit is declared `enabled`, meaning it starts on boot. The detected state confirms it is actively running on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a last snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

| Tier | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

Drift is computed by comparing `defined` against `detected`. The `future` tier is explicitly excluded from drift calculations. For `ai-master`, all three tiers align — no drift.

### Port Map

| Port | Service | Direction |
|---|---|---|
| `8090` | `raphael-web` | Inbound (HTTP) |
| `${INVENTORY.ai-master.ssh_port}` | SSH | Inbound (admin) |

No outbound-only service ports are declared. As orchestrator, `ai-master` initiates SSH connections to other nodes but does not expose additional listening ports beyond `raphael-web`.

### Drift Status

```
defined: active
detected: active
drift: none
```

The node is fully converged. No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing systems through declarative, version-controlled configuration files rather than manual setup. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name (e.g., `ai-master.home.local`) that uniquely identifies a host on the network. |
| **LLM** | Large Language Model — a neural network trained on text data to generate, summarize, and reason about language. |
| **RAG** | Retrieval-Augmented Generation — an architecture pattern where an LLM retrieves relevant documents from a vector store before generating a response, improving factual accuracy. |
| **Drift** | The divergence between *defined* state (what the operator intends) and *detected* state (what the machine actually reports). Zero drift means perfect convergence. |
| **Orchestrator** | A node or tool that automates the provisioning, configuration, and management of other machines — in this case, via Ansible playbooks. |
| **Control Plane** | The management layer of a system responsible for decision-making, coordination, and configuration — as opposed to the data plane, which handles actual workloads. |
| **Systemd** | The init system and service manager used by most modern Linux distributions; manages unit files (services, mounts, timers) and their lifecycle. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel math, commonly used for AI inference and training workloads. |
| **x86_64** | The 64-bit instruction set architecture used by most Intel and AMD desktop/server CPUs, as opposed to ARM-based architectures like aarch64. |
| **Playbook** | An Ansible file (YAML) that defines a sequence of tasks to automate configuration or deployment across target nodes. |
| **Inventory** | The Ansible inventory file (`inventory.json`) that lists all managed nodes, their addresses, credentials, and variables. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:41 AM EST.*
