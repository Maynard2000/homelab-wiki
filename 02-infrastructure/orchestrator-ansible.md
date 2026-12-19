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

### Core Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **Playbooks** — top-level Ansible playbooks targeting specific role groups or individual hosts.
- **Roles** — reusable Ansible role directories (tasks, templates, handlers, defaults) for each service tier.
- **`inventory.json`** — the canonical host-to-IP mapping and connection metadata.
- **`profile_infra.yaml`** — infrastructure profile definitions including role slots, service assignments, and hardware capability descriptors.

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile declares the node *should* be running.
2. **Detected Roles** — what the node is *actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When all match, the node is `SYNCED`. This status is surfaced in the Raphael system prompt via the `lab-runner` tooling, which iterates over the node registry and generates status lines like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This gives Raphael real-time awareness of infrastructure state without requiring manual checks.

### Service Assignments

Services are assigned per-node through `profile_infra.yaml` and deployed via Ansible roles. Key service mappings include:

| Service | Target Node | Description |
|:---|:---|:---|
| `raphael-web` | `ai-master` | Control plane web interface |
| `raphael-router` | `orin-nano` | Fast triage routing layer |
| `raphael-stt` / `raphael-tts` | `orin-nano` | Speech-to-text / text-to-speech |
| `raphael-rag` + Qdrant | `orin-nano` | Vector DB and RAG pipeline |
| `llama-server` | `maynard-Z170N-Gaming-5` | Fast GPU inference (Tier-1) |
| `llama-server` | `agx-orin` | Deep reasoning inference (Tier-2) |

---

## Deployment & Wiring

### Execution Model

All provisioning changes flow through explicit Ansible playbook execution on `ai-master`. The system enforces a **no-automatic-halt** policy — meaning infrastructure changes are never silently blocked or auto-rolled-back. Instead, drift is detected and reported, and the operator must explicitly approve and run the relevant playbook to reconcile state.

### Typical Workflow

1. **Update `profile_infra.yaml`** — declare new role assignments or service changes.
2. **Update `inventory.json`** — if new hosts are added or IPs change.
3. **Run the target playbook** — `ansible-playbook` from `~/homelab-iac` targeting the affected hosts or role groups.
4. **Verify drift status** — the Cluster 3-State check confirms `SYNCED` after reconciliation.

### Key Paths

| Item | Path / Location |
|:---|:---|
| IaC Repository | `~/homelab-iac` on `ai-master` |
| Inventory File | `inventory.json` in repo root |
| Infra Profile | `profile_infra.yaml` in repo root |
| Drift Detection | `lab-runner/tools/__init__.py` |

### Integration with Raphael

The `lab-runner` Python tooling reads the node registry (populated from inventory and profile data) and builds system prompt sections that include the Cluster 3-State architecture summary. This means Raphael always has current infrastructure awareness baked into its context, enabling it to reason about deployment state, identify drift, and suggest remediation — all grounded in the live Ansible-managed inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring, deploying, and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — a technique where an LLM retrieves relevant documents from a vector store before generating a response. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **STT** | Speech-to-Text — converting spoken audio into written text (also called ASR). |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for ML inference. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Drift** | A state mismatch between what infrastructure is *declared* to be (defined) and what it *actually* is (detected). |
| **SYNCED** | Status indicating defined and detected states match — no drift present. |
| **Cluster 3-State Model** | The provisioning pattern evaluating each node across defined roles, detected roles, and future roles. |
| **Playbook** | An Ansible file containing ordered tasks and configurations to apply to target hosts. |
| **Role** | In Ansible, a reusable directory of tasks, templates, and defaults. In this context, also a functional assignment for a node. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials, groups). |
| **Stateless** | A design principle where a node holds no persistent workload state — it can be rebuilt or replaced without data loss. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 12:39 PM EST.*
