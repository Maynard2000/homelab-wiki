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

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the infrastructure profile *says* the node should be running.
2. **Detected Roles** — what the node is *actually* running at inspection time.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. The logic (implemented in `lab-runner/tools/__init__.py`) iterates over all nodes and flags each as:

- **`SYNCED`** — defined roles match detected roles, and defined services match detected services.
- **`DRIFT`** — any mismatch between defined and detected state.

This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This output feeds into the Raphael system prompt builder (`build_system_prompt`), giving the AI assistant real-time awareness of cluster health and role alignment.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `lab-runner/tools/__init__.py` | Drift detection logic, registry, prompt builder |

### Role Slot Details

The `profile_infra.yaml` file defines the role slot for each node. The Sensory & RAG Hub (`orin-nano`) carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **Qdrant** — vector database for RAG retrieval
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The Tier-1 and Tier-2 nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but serve different inference tiers — fast tactical responses vs. high-context deep reasoning.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy: the controller never pauses or blocks execution autonomously. Every infrastructure change requires deliberate playbook invocation.

### Playbook Repository

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains all playbooks, roles, and inventory files. This is the canonical source — no ad-hoc configuration changes should be made directly on target nodes.

### Dynamic Address Resolution

Rather than hardcoding IPs in playbooks, all node references use inventory variable syntax:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
```

This means if a node's IP changes (e.g., DHCP renewal), updating `inventory.json` is sufficient — all playbooks and role definitions automatically resolve the new address.

### Drift Detection Integration

The drift detection system runs as part of the `lab-runner` toolchain. It reads node configuration from the inventory, compares defined vs. detected state, and outputs structured status that feeds into Raphael's system prompt. This gives the AI assistant contextual awareness of which nodes are in sync and which have drifted, enabling informed recommendations for remediation playbooks.

### Deployment Flow

1. **Define** desired state in `profile_infra.yaml` and `inventory.json`.
2. **Commit** changes to `homelab-iac` repository.
3. **Execute** the relevant Ansible playbook from `ai-master`.
4. **Verify** drift status via the 3-state detection system.
5. **Remediate** any `DRIFT` nodes with targeted playbooks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that provisions and manages infrastructure using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where retrieved documents augment the model's context for better answers. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor used for parallel workloads like AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **DRIFT** | A status flag indicating that a node's actual running state differs from its defined desired state. |
| **SYNCED** | A status flag indicating that a node's actual running state matches its defined desired state. |
| **3-State Model** | The architecture pattern of tracking defined roles, detected roles, and future roles per node to detect and plan infrastructure changes. |
| **Playbook** | An Ansible file containing a list of tasks and configurations to apply to target nodes. |
| **Inventory** | The Ansible configuration file (here `inventory.json`) that lists all managed nodes and their connection details. |
| **Control Plane** | The node responsible for orchestration and management of other nodes, rather than running primary workloads. |
| **Qdrant** | A vector database used to store and retrieve embeddings for RAG pipelines. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 07:34 PM EST.*
