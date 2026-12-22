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

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with its orchestration-only role. No inference engines (`llama-server`), vector databases (`qdrant`), or RAG services (`raphael-rag`) are deployed here; those run on `agx-orin` and `maynard-Z170N-Gaming-5`.

### Loaded Models

```
loaded_models: []
```

Empty. This node performs zero model inference. All [LLM](/06-learning/how-rag-works) workloads are distributed:

- **`agx-orin`** → `Qwen4-35B-A3B-UD-IQ4_XS` (tier-2 deep strategist)
- **`maynard-Z170N-Gaming-5`** → `qwen2.5-coder-7b` (tier-1 fast tactician)

## Deployment & Wiring

### Systemd

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts automatically on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file (schema version `1.0`) serves as the authoritative state manifest, with an inventory snapshot timestamp of `2026-12-03T13:50:21Z`.

State semantics follow a three-layer model:

- **Defined** — operator-authored intent; authoritative
- **Detected** — machine-observed reality; read-only, refreshed by discovery
- **Future** — planned work; excluded from drift calculations

### Network Wiring

| Destination | Port | Purpose |
|---|---|---|
| localhost | `8090` | Raphael web UI |
| fleet nodes | SSH | Ansible playbook dispatch |

The node communicates outbound to all registered fleet nodes (`agx-orin`, `maynard-Z170N-Gaming-5`, `orin-nano`, `pihole`) over SSH for configuration management. Inbound traffic is limited to the Raphael web UI on port `8090`.

### Drift Monitoring

Drift is computed by comparing `defined` vs. `detected` across status, roles, and services. For `ai-master`, all three dimensions match — drift is **none**. No remediation playbooks are needed.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuration management and application deployment. Uses YAML-based playbooks to drive changes across multiple machines over SSH. |
| **Control Plane** | The management layer of a system — the node that orchestrates, configures, and monitors other nodes rather than performing primary workloads itself. |
| **Drift** | The difference between *defined* intent (what the operator wants) and *detected* reality (what the machine is actually doing). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.home.local`), including both hostname and domain. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, commonly used for AI/ML inference workloads. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **LLM** | Large Language Model — an AI model trained on vast text data to generate, summarize, and reason about language (e.g., Qwen, GPT). |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM's response is enriched by fetching relevant documents from a vector database before generating an answer. |
| **SSH** | Secure Shell — a cryptographic network protocol for securely accessing and managing remote machines over an unsecured network. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. Manages system startup, service lifecycle, and logging via unit files. |
| **x86_64** | A CPU architecture (also called amd64) used by most Intel and AMD desktop/server processors. Distinguishes this node from ARM-based nodes like the Jetson AGX Orin. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 03:30 PM EST.*
