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
| Registered | `true` |

All endpoint values resolve at runtime from `inventory.json`. The node is registered and reachable — its detected status is `active`, confirming live connectivity.

### Services

`ai-master` runs a single managed service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is defined as `enabled` in `profile_infra.yaml` and confirmed `running` in the detected state. No other services are defined, detected, or planned for this node.

### Loaded Models

```
loaded_models: []
```

The empty model list is intentional. `ai-master` is not an inference node. Model serving is handled by:

- **`maynard-Z170N-Gaming-5`** — runs `qwen2.5-coder-7b` on port `8080` (GTX 1080 Ti)
- **`agx-orin`** — runs `Qwen4-35B-A3B-UD-IQ4_XS` on port `8080` (Jetson AGX Orin)

## Deployment & Wiring

### State Semantics

The homelab uses a three-state model defined in `profile_infra.yaml`:

| State | Meaning |
|---|---|
| `defined` | Operator-authored intent; authoritative |
| `detected` | Machine-observed reality; read-only |
| `future` | Planned work; excluded from drift |

For `ai-master`, all three states align: `defined: active`, `detected: active`, `future: active`. Drift is **none**.

### Inventory & IaC Integration

`ai-master` is defined in `profile_infra.yaml` under `nodes.ai-master` with `registered: true`. Its hardware specs and endpoint details use `${INVENTORY.ai-master.*}` variable interpolation, pulling live values from `~/homelab-iac/inventory.json`. The IaC repo lives at `~/homelab-iac`, and the inventory snapshot date is `2026-12-03T13:50:21Z`.

As the Ansible orchestrator, `ai-master` is the node from which playbooks are issued to the rest of the fleet. It manages:

- **Service lifecycle** across all registered nodes
- **Inventory state** — keeping `inventory.json` and `profile_infra.yaml` in sync
- **Drift detection** — comparing `defined` vs `detected` states

### Port Map

| Port | Service | Node |
|---|---|---|
| `8090` | `raphael-web` | `ai-master` |
| `8080` | `llama-server` | `maynard-Z170N-Gaming-5` |
| `8080` | `llama-server` | `agx-orin` |
| `8002` | `raphael-rag` | `agx-orin` |
| `6333` | `qdrant` | `agx-orin` |

Only port `8090` is local to `ai-master`. The remaining ports belong to inference and RAG services on other nodes.

### Drift Status

```
drift: none
```

No discrepancies exist between what is defined (intent) and what is detected (reality). The node is fully converged.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **IaC** | **Infrastructure as Code** — managing servers and services through declarative config files rather than manual setup. Here, `profile_infra.yaml` and `inventory.json` serve this role. |
| **FQDN** | **Fully Qualified Domain Name** — the complete domain name for a host (e.g., `ai-master.home.local`), used for DNS resolution. |
| **RAG** | **Retrieval-Augmented Generation** — an AI pattern where a language model retrieves relevant documents before generating a response. The `raphael-rag` service on `agx-orin` implements this. |
| **Drift** | The gap between **defined** state (what you want) and **detected** state (what's actually running). Zero drift means perfect alignment. |
| **Orchestrator** | A node or tool that automates the configuration and management of other machines. `ai-master` uses Ansible to push playbooks fleet-wide. |
| **Control Plane** | The management layer of a system — as opposed to the data plane (actual workloads). `ai-master` is the control plane; inference nodes are the data plane. |
| **Playbook** | An Ansible file containing a list of tasks to automate on remote hosts. Issued from `ai-master` to configure other nodes. |
| **GPU** | **Graphics Processing Unit** — a hardware accelerator used for AI inference. `ai-master` has none; other nodes carry NVIDIA GPUs. |
| **x86_64** | The 64-bit processor architecture used by most desktop/server CPUs (Intel, AMD). Contrasts with `aarch64` (ARM) used by Jetson nodes. |
| **systemd unit** | A service file managed by `systemd`, Linux's init system. `raphael-web.service` is the unit file for the web UI on `ai-master`. |
| **Variable interpolation** | Substituting `${INVENTORY.node.property}` placeholders with real values from `inventory.json` at runtime, keeping configs DRY. |
| **LLM** | **Large Language Model** — an AI model trained on text data for generation tasks. Served by `llama-server` on the GPU nodes, not on `ai-master`. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 05:08 PM EST.*
