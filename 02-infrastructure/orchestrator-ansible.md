# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit Ansible playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

## Configuration & Components

### Inventory & Profile Files

Provisioning state is split across two complementary files that together eliminate manual IP tracking:

- **`inventory.json`** — The machine-readable host registry. Each entry maps a hostname to its IP address, SSH connection parameters, and group membership. Playbooks reference hosts by variable (e.g., `${INVENTORY.ai-master.ip}`) rather than literal addresses, so a single IP change propagates everywhere on the next run.
- **`profile_infra.yaml`** — The role and service definition file. Each node slot declares its **defined roles** (what it *should* be running), **detected roles** (what Ansible discovers at runtime), and **future roles** (planned but not yet deployed). Service assignments like `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, and `llama-server` are bound to specific role slots here.

### Drift Detection

The `lab-runner` tooling reads both files and computes a per-node drift status:

```
drift = "DRIFT" if (defined_roles != detected_roles
                     or defined_services != detected_services)
          else "SYNCED"
```

Each node is reported as a line such as:

```
- ai-master [SYNCED]: defined_roles=control-plane, detected_roles=control-plane, future_roles=
```

This output feeds into the Raphael system prompt so the AI assistant always has an accurate, real-time picture of cluster state. A `DRIFT` flag means the node's actual configuration has diverged from what `profile_infra.yaml` declares — typically requiring a targeted playbook run to reconcile.

### Key Services by Node

| Service | Hosted On | Function |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane UI & API |
| `raphael-router` | `orin-nano` | Fast triage & request routing |
| `raphael-stt` / `tts` | `orin-nano` | Speech-to-text / text-to-speech |
| `raphael-rag` + Qdrant | `orin-nano` | Vector DB & retrieval pipeline |
| `llama-server` | `maynard-Z170N-Gaming-5` | Tier-1 fast GPU inference |
| `llama-server` | `agx-orin` | Tier-2 deep reasoning |

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a **human-in-the-loop** gate:

1. **Plan** — Edit `profile_infra.yaml` or `inventory.json` to declare the desired state.
2. **Diff** — Run the drift detection tooling to see which nodes are `DRIFT` vs. `SYNCED`.
3. **Execute** — Run the targeted Ansible playbook. No playbook executes automatically; every run requires explicit approval.

This design prevents runaway automation from halting or misconfiguring nodes. The system will never self-halt — it will only flag drift and wait for operator action.

### Address Resolution

Playbooks never hardcode IPs. Instead, they reference inventory variables:

- `${INVENTORY.ai-master.ip}` resolves to `ai-master`'s current address.
- `${INVENTORY.orin-nano.ip}` resolves to `orin-nano`'s current address.
- `${INVENTORY.maynard-Z170N-Gaming-5.ip}` resolves to the Tier-1 node.
- `${INVENTORY.agx-orin.ip}` resolves to the Tier-2 node.

This means DHCP changes, hardware swaps, or network reorganizations only require a single update to `inventory.json` — all playbooks pick up the change automatically.

### Repository Layout

The `homelab-iac` repository lives at `~/homelab-iac` on `ai-master`. It contains the playbooks, inventory files, and role definitions that collectively define the entire cluster's desired state. The `lab-runner` Python tooling sits alongside it, providing drift detection and system-prompt generation for the Raphael AI layer.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. No agent software needed on target machines — it uses SSH. |
| **IaC** | *Infrastructure as Code* — the practice of managing servers, networks, and services through code files (like YAML/JSON) instead of manual configuration. |
| **DRIFT** | A status flag meaning a node's *actual* configuration differs from its *declared* configuration. Signals that something needs to be reconciled. |
| **SYNCED** | A status flag meaning a node's actual configuration matches its declared configuration. Everything is in agreement. |
| **Defined Roles** | What a node is *supposed* to be doing, according to `profile_infra.yaml`. |
| **Detected Roles** | What a node is *actually* doing, discovered at runtime by Ansible. |
| **Future Roles** | Roles planned for a node but not yet deployed. |
| **Cluster 3-State Model** | The architecture pattern of tracking each node across three dimensions: defined, detected, and future — enabling precise drift detection. |
| **RAG** | *Retrieval-Augmented Generation* — a technique where an AI model retrieves relevant documents from a database before generating a response, improving accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings (numerical representations of text/images) for the RAG pipeline. |
| **NFS** | *Network File System* — a protocol that lets one machine share folders over the network so other machines can read/write them as if local. |
| **STT / TTS** | *Speech-to-Text* (converting spoken audio to written words) and *Text-to-Speech* (converting written text to spoken audio). |
| **GPU Inference** | Running a trained AI model on a GPU to generate outputs (e.g., text completions). "Inference" means using the model, not training it. |
| **Playbook** | An

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:19 AM EST.*
