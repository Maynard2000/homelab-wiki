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

All endpoint values resolve at runtime from `inventory.json`. The node is **registered** (`registered: true`), meaning it is actively tracked by the IaC pipeline and included in Ansible inventory scans.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard that presents homelab status, node health, and infrastructure topology. It is the only service defined, detected, and running on this node. No future services are planned.

### Model Workloads

`ai-master` has an **empty `loaded_models` list**. It does not run any LLM inference. This is by design: the node's role is orchestration and UI delivery, not computation. Inference is handled by:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with a snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-tier model:

- **Defined** — operator-authored intent; authoritative
- **Detected** — machine-observed reality; read-only, refreshed by discovery
- **Future** — planned work; excluded from drift calculations

### Service Management

The `raphael-web.service` is managed via systemd (or the node's configured init system, resolved from `${INVENTORY.ai-master.init}`). The service is set to `enabled` state, ensuring it starts on boot. Port `8090` is the sole externally-facing port on this node.

### Drift Monitoring

Drift is calculated by comparing `defined` vs. `detected` states. For `ai-master`, drift is **none** across all dimensions:

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

This clean drift state means the node is fully compliant with its declared intent — no manual intervention required.

### Fleet Context

`ai-master` sits at the top of the node hierarchy as the management brain. The other registered nodes it orchestrates include `maynard-Z170N-Gaming-5` (tier-1 inference, GTX 1080 Ti) and `orin-nano`. The `agx-orin` node is currently **unregistered** (`registered: false`) with drift **present** (defined as active, detected as unreachable), making `ai-master`'s own clean state even more critical as the stable anchor of the fleet.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | Infrastructure as Code — managing servers through declarative config files rather than manual setup |
| **Ansible** | An automation tool that pushes configuration and commands to remote machines over SSH |
| **Drift** | The gap between what you *declared* a system should look like and what it *actually* looks like |
| **FQDN** | Fully Qualified Domain Name — the complete domain address of a host (e.g., `ai-master.homelab.local`) |
| **GPU** | Graphics Processing Unit — a specialized chip for parallel computation, commonly used for AI inference |
| **LLM** | Large Language Model — an AI model trained on text, capable of generation and reasoning |
| **RAM** | Random Access Memory — the working memory of a computer |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM pulls in external knowledge before answering |
| **SSH** | Secure Shell — the encrypted protocol used to remotely control a machine |
| **systemd** | The default init system on most modern Linux distributions; manages services and boot processes |
| **UI** | User Interface — the visual dashboard or screen a human interacts with |
| **x86_64** | The standard 64-bit processor architecture used by Intel and AMD desktop/server CPUs |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:53 PM EST.*
