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

The endpoint block is registered (`registered: true`) and resolves dynamically from `inventory.json`. SSH access from `ai-master` to other nodes is the mechanism by which Ansible playbooks are dispatched across the fleet.

### Services

`ai-master` runs a single defined service:

| Service | Port | Unit | State |
|---|---|---|---|
| `raphael-web` | `8090` | `raphael-web.service` | enabled & running |

This is the **Raphael web UI** — the operator-facing dashboard for the homelab. It is the only service on this node, consistent with the node's orchestration-only role. No inference engines (`llama-server`), vector databases (`qdrant`), or RAG services (`raphael-rag`) are hosted here; those are deployed on the GPU nodes.

### Loaded Models

```
loaded_models: []
```

Empty by design. `ai-master` does not serve any LLM or vision model. Inference is delegated to:

- **`agx-orin`** — runs `llama-server` on port `8080` with `Qwen4-35B-A3B-UD-IQ4_XS` (currently unreachable, drift present)
- **`maynard-Z170N-Gaming-5`** — runs `llama-server` on port `8080` with `qwen2.5-coder-7b` (active, no drift)

## Deployment & Wiring

### Systemd Unit

The `raphael-web` service is managed as a systemd unit (`raphael-web.service`) with `state: enabled`, meaning it starts on boot. The detected state confirms it is currently `running` on port `8090`.

### Ansible Orchestration

As the `ansible-orchestrator`, `ai-master` is the node from which all Ansible playbooks are issued. The IaC repository lives at `~/homelab-iac` and the inventory source is `~/homelab-iac/inventory.json`. The `profile_infra.yaml` file serves as the declarative state manifest — it defines what each node *should* look like (defined), what it *actually* looks like (detected), and what is *planned* (future). Drift is computed by comparing defined vs. detected.

### Network Topology

`ai-master` communicates with fleet nodes over SSH. Key ports in the homelab relevant to `ai-master`'s orchestration role:

| Hostname (`IP`) | Port | Service |
|---|---|---|
| `ai-master` (dynamic) | `8090` | `raphael-web` |
| `maynard-Z170N-Gaming-5` (dynamic) | `8080` | `llama-server` |
| `agx-orin` (dynamic) | `8080` | `llama-server` |
| `agx-orin` (dynamic) | `6333` | `qdrant` |
| `agx-orin` (dynamic) | `8002` | `raphael-rag` |

All IPs resolve from `inventory.json` at runtime. SSH ports are node-specific and also resolved dynamically.

### Drift & Health

| Dimension | Defined | Detected | Drift |
|---|---|---|---|
| Status | active | active | none |
| Roles | control-plane, ansible-orchestrator | control-plane, ansible-orchestrator | none |
| Services | raphael-web:8090 | raphael-web:8090 (running) | none |

Zero drift across all dimensions. The node is fully aligned with its declared intent.

### Playbook & Inventory Integration

The `profile_infra.yaml` schema version is `1.0`. The inventory snapshot timestamp is `2026-12-03T13:50:21Z`. State semantics follow a three-tier model:

- **Defined** — operator-authored intent; authoritative
- **Detected** — machine-observed reality; read-only, refreshed by discovery
- **Future** — planned work; excluded from drift calculations

`ai-master` has no `future` entries — no planned role additions, service additions, or model deployments are queued for this node.

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **Ansible** | An open-source automation tool for configuring and managing remote systems using YAML-based playbooks. `ai-master` is the node that runs these playbooks. |
| **Control Plane** | The management layer of a system — the node responsible for directing other nodes rather than doing raw work itself. |
| **Drift** | The difference between what a node is *declared* to be (defined) and what it *actually* is (detected). Zero drift means perfect alignment. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host (e.g., `ai-master.homelab.local`). |
| **GPU** | Graphics Processing Unit — a specialized processor for parallel computation, commonly used for AI inference. `ai-master` has none. |
| **IaC** | Infrastructure as Code — the practice of managing infrastructure through declarative, version-controlled files rather than manual configuration. |
| **LLM** | Large Language Model — an AI model trained on text data to generate and understand language (e.g., Qwen, Llama). |
| **Orchestrator** | The component or node that coordinates and dispatches work across other nodes. Here, `ai-master` orchestrates the fleet via Ansible. |
| **RAG** | Retrieval-Augmented Generation — an AI technique that combines a language model with a vector database to ground responses in external knowledge. |
| **SSH** | Secure Shell — the protocol used for encrypted remote terminal access. Ansible uses SSH to reach fleet nodes. |
| **Systemd** | The init

---
*Curated by Raphael from Git + RAG on 2026-12-19 06:21 PM EST.*
