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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`), meaning it is actively tracked by the IaC pipeline.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only mandate. No inference engines, vector databases, or RAG services run here; those are deployed on `agx-orin` (ports `6333`, `8002`, `8080`) and `maynard-Z170N-Gaming-5` (port `8080`).

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not host any LLM or vision model.

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **Defined** — operator-authored intent; authoritative.
- **Detected** — machine-observed reality; read-only, refreshed by discovery.
- **Future** — planned work; excluded from drift calculations.

### Drift Monitoring

Drift is computed by comparing `defined` vs. `detected` states. For `ai-master`, drift is **none** across all dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | `active` | `active` | none |
| Roles | `control-plane`, `ansible-orchestrator` | `control-plane`, `ansible-orchestrator` | none |
| Services | `raphael-web:8090` | `raphael-web:8090` (running) | none |

This clean drift state means no manual intervention is required — the node is operating exactly as specified.

### systemd Unit

The `raphael-web.service` unit is managed by the node's init system (resolved dynamically via `${INVENTORY.ai-master.init}`). It is configured as `enabled`, meaning it starts on boot, and is currently in a `running` state on port `8090`.

### Fleet Context

`ai-master` sits at the top of the node hierarchy as the management brain. The other registered nodes it orchestrates are:

| Node | Role | Accelerator |
|---|---|---|
| `maynard-Z170N-Gaming-5` | tier-1-fast-tactician | GTX 1080 Ti |
| `orin-nano` | (see node page) | (dynamic) |
| `pihole` | (DNS/ad-block) | none |

Note: `agx-orin` is currently **unregistered** (`registered: false`) with drift **present** — its detected state is `unreachable` despite a defined state of `active`. This is a known issue on that node, not on `ai-master`.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files instead of manual setup. |
| **RAM** | Random Access Memory — the working memory of a computer. |
| **SSH** | Secure Shell — encrypted remote login protocol used to manage servers. |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a machine (e.g., `ai-master.home.lan`). |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel computation, commonly used for AI inference. |
| **LLM** | Large Language Model — an AI model that generates and processes text (e.g., Qwen, Llama). |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in external documents before answering. |
| **Drift** | The gap between what you *said* should happen (defined) and what *actually* happened (detected). |
| **systemd** | The default init system on most modern Linux distributions; manages services and boot-time startup. |
| **Ansible** | An automation tool that configures multiple machines from a central control node using YAML playbooks. |
| **Control plane** | The management layer that directs other nodes — as opposed to the data plane, which does the actual work. |
| **Orchestrator** | The node or tool that coordinates deployment and configuration across a fleet of machines. |
| **Inventory** | A structured file (`inventory.json`) listing all known nodes, their addresses, and hardware specs. |
| **Schema version** | A version tag on a config file ensuring tools parse it correctly; `ai-master` uses `1.0`. |
| **x86_64** | The standard 64-bit processor architecture used by Intel and AMD desktop/server CPUs. |
| **aarch64** | The 64-bit ARM architecture, used by devices like the NVIDIA Jetson AGX Orin. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:39 AM EST.*
