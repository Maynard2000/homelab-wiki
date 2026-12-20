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

Each node's address is resolved via inventory variables (e.g., `${INVENTORY.ai-master.ip}`), ensuring that IP changes propagate automatically without playbook edits.

---

## Configuration & Components

### Cluster 3-State Drift Detection

The provisioning system evaluates each node against three role dimensions:

| State | Meaning |
|:---|:---|
| **Defined** | Roles declared in `profile_infra.yaml` |
| **Detected** | Roles actually running on the node |
| **Future** | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged **`DRIFT`**. When they align, the node is **`SYNCED`**. This check is performed programmatically in the `lab-runner` tooling, which iterates over all nodes in the inventory, compares role and service dictionaries, and outputs a status line per host:

```
- hostname [DRIFT]: defined_roles=..., detected_roles=..., future_roles=...
```

This mechanism ensures the homelab owner always knows when a node has drifted from its intended configuration — whether from manual intervention, failed deploys, or hardware changes.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

The `profile_infra.yaml` file is the authoritative definition of what each node *should* be doing. It defines role slots (Control Plane, Sensory & RAG Hub, Tier-1 Fast Tactician, Tier-2 Deep Strategist) and maps them to specific hostnames and service bundles. The `inventory.json` file handles the networking layer — resolving hostnames to live IP addresses so playbooks never hardcode network details.

### Raphael Service Assignments by Node

| Hostname | Services Deployed |
|:---|:---|
| `ai-master` | `raphael-web` (control plane) |
| `orin-nano` | `raphael-router`, `raphael-stt`, `raphael-tts`, `raphael-rag`, Qdrant, OtterWiki, NFS |
| `maynard-Z170N-Gaming-5` | `llama-server` (fast inference) |
| `agx-orin` | `llama-server` (deep reasoning), Qdrant/RAG mirror |

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks executed from `ai-master`. The workflow is:

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Run** the appropriate playbook from `~/homelab-iac` on the control plane.
3. **Verify** drift status — nodes report `SYNCED` or `DRIFT` after execution.

The system enforces a **no automatic halt** policy: if a playbook detects a mismatch or error, it does not silently stop. Instead, it surfaces the drift state for manual review and explicit re-approval. This prevents partial deploys from leaving nodes in an unknown state without the operator's knowledge.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — role-specific Ansible playbooks for each node type.
- **Inventory** — `inventory.json` for host resolution.
- **Profiles** — `profile_infra.yaml` for role/service definitions.
- **Documentation** — `ARCHITECTURE.md` as the canonical reference.

### Drift Detection Integration

The `lab-runner` tooling integrates with the Ansible inventory to perform runtime drift checks. It loads the node registry, iterates over each host's configuration, and compares defined vs. detected roles and services. This runs as part of the Raphael control plane's awareness cycle, feeding status into the system prompt builder so the AI assistant always has current infrastructure state.

### Network Resolution

All inter-node communication uses inventory-resolved addresses. No playbook contains hardcoded IPs. When a node's address changes (e.g., DHCP renewal), updating `inventory.json` is sufficient — all playbooks and service references automatically resolve to the new address via variable interpolation.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple machines using declarative playbooks written in YAML. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual hardware configuration. |
| **RAG** | Retrieval-Augmented Generation — an AI technique where the model fetches relevant documents before generating a response, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — the field of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag indicating a node's actual configuration differs from its intended (defined) configuration. |
| **SYNCED** | A status flag indicating a node's actual configuration matches its intended configuration. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **YAML** | Yet Another Markup Language — a human-readable data format used extensively in Ansible playbooks and configuration files. |
| **DHCP** | Dynamic Host Configuration Protocol — the network service that automatically assigns IP addresses to devices. |
| **3-State Model** | The homelab's architecture pattern where each node tracks defined roles (intended), detected roles (actual), and future roles (planned). |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:10 PM EST.*
