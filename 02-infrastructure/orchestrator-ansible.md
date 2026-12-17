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

The `lab-runner` tooling reads node configuration from the inventory and evaluates each node's role state programmatically. For every host, the system compares:

- **`roles.defined`** — what the inventory declares the node should be running.
- **`roles.detected`** — what the node is actually running.
- **`roles.future`** — planned or upcoming role assignments.
- **`services.defined`** vs. **`services.detected`** — same comparison at the service level.

If either `defined` or `detected` diverges between roles or services, the node is flagged `DRIFT`. When all states match, the node reports `SYNCED`. This produces a structured status line per node:

```
- hostname [DRIFT]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds directly into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster health and role alignment.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `SKILLS.md` | Skill definitions referencing infra profiles |

### Raphael Service Assignments by Node

The `orin-nano` node carries the densest service load: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, and NFS exports. The `maynard-Z170N-Gaming-5` and `agx-orin` nodes both run `llama-server` but at different tiers — fast tactical inference versus high-context deep reasoning respectively.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design philosophy is **no automatic halt** — the system never self-terminates or blocks on drift. Instead, drift detection surfaces the discrepancy, and a human operator must approve and execute the corrective playbook.

### Deployment Flow

1. **Inventory resolution** — `inventory.json` provides live host addresses; `profile_infra.yaml` declares desired roles and services.
2. **Drift evaluation** — `lab-runner` tooling compares defined vs. detected state across all nodes.
3. **Playbook authoring** — corrections are written as Ansible playbooks in `~/homelab-iac`.
4. **Manual approval & execution** — operator reviews and runs the playbook; no automated remediation.

### Port & Service Wiring

Service assignments are defined in `profile_infra.yaml` and resolved at runtime. The `raphael-router` on `orin-nano` acts as the fast-triage entry point, dispatching to the appropriate inference tier. GPU inference on `maynard-Z170N-Gaming-5` handles latency-sensitive code and ops tasks, while `agx-orin` absorbs high-context reasoning workloads and vision/ML offloads.

### Integration with Raphael Control Plane

The `build_system_prompt` function in `lab-runner` ingests the Cluster 3-State output and injects it into the Raphael AI system prompt. This closes the loop: Ansible provisions infrastructure → drift detection monitors state → Raphael AI is aware of cluster topology and health → operators make informed provisioning decisions.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing a node to access files over a network as if they were local. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel workloads like ML inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's defined configuration does not match its detected running state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | The pattern of tracking each node's `defined`, `detected`, and `future` roles to surface configuration drift. |
| **Playbook** | An Ansible file containing ordered tasks that automate configuration changes on target nodes. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials, variables). |
| **Control Plane** | The node responsible for orchestration and management rather than heavy workload execution. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:00 PM EST.*
