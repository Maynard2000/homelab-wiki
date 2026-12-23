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

All endpoint values resolve at runtime from `inventory.json`. The node is reachable via SSH on its configured port and is registered in the homelab inventory with `registered: true`.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

The `raphael-web` service is the operator-facing dashboard — the web UI through which the homelab owner interacts with the fleet. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No future services are planned for this node.

### Model Workloads

`loaded_models: []` — this node hosts no LLM or inference models. All model serving is delegated to:

- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` via `llama-server` on port `8080`
- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` via `llama-server` on port `8080`

## Deployment & Wiring

### Systemd

The sole service unit is `raphael-web.service`, managed by the system's init system (resolved dynamically from inventory). The unit is set to `enabled`, meaning it starts on boot. The service binds to port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which Ansible playbooks are issued against the rest of the fleet. The IaC repository lives at `~/homelab-iac`, and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state document — it defines what each node *should* look like, and discovery refreshes the *detected* state for drift comparison.

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | `raphael-web` | `ai-master` |
| `8080` | `llama-server` | `agx-orin` |
| `8080` | `llama-server` | `maynard-Z170N-Gaming-5` |
| `6333` | `qdrant` | `agx-orin` |
| `8002` | `raphael-rag` | `agx-orin` |

### Inventory & Drift

The node's status across all three dimensions — `defined`, `detected`, and `future` — is `active`. Drift is `none`, meaning the operator's declared intent in `profile_infra.yaml` matches the machine-observed reality without discrepancy. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files rather than manual setup. |
| **SSH** | **Secure Shell** — encrypted protocol for remote terminal access to a machine. |
| **FQDN** | **Fully Qualified Domain Name** — a domain name that specifies its exact position in the DNS tree (e.g., `ai-master.homelab.local`). |
| **LLM** | **Large Language Model** — an AI model trained on text to generate, summarize, or reason about language. |
| **GPU** | **Graphics Processing Unit** — a specialized processor optimized for parallel math, used here for AI inference. |
| **Drift** | The gap between *defined* intent (what you declared) and *detected* reality (what the machine is actually doing). Zero drift means they match. |
| **Ansible** | An automation tool that pushes configuration and commands to remote machines over SSH using YAML-based playbooks. |
| **systemd** | The default init system on most modern Linux distributions; manages services (start, stop, enable-on-boot). |
| **Raphael** | The custom web UI and RAG system built for this homelab, providing the operator dashboard and retrieval-augmented generation. |
| **RAG** | **Retrieval-Augmented Generation** — an AI pattern where a model's response is grounded by fetching relevant documents from a vector database before generating. |
| **Qdrant** | An open-source vector database used to store and search embeddings for the RAG pipeline. |
| **gguf** | A binary file format for storing model weights, commonly used with `llama.cpp`-based inference servers. |

---
*Curated by Raphael from Git + RAG on 2026-12-22 09:04 PM EST.*
