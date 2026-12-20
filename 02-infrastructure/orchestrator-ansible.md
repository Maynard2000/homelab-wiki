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
| `defined` | Roles declared in `profile_infra.yaml` |
| `detected` | Roles actually running on the node |
| `future` | Planned roles not yet deployed |

When `defined` roles diverge from `detected` roles — or when defined services don't match detected services — the node is flagged **`DRIFT`**. When they align, the node is **`SYNCED`**. This check is performed programmatically by iterating over the node registry:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

This logic lives in `lab-runner/tools/__init__.py` and feeds into the Raphael system prompt builder, giving the AI real-time awareness of cluster state.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **Qdrant** — vector database for RAG
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **OtterWiki** — wiki service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` for GPU inference, but at different tiers — `maynard` handles fast code and ops tasks, while `agx-orin` handles high-context deep reasoning with vision/ML offload capabilities.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no automatic halt** policy — meaning the cluster will never freeze or stop due to a provisioning failure. Instead, changes require manual playbook approval before execution, preventing runaway automation from destabilizing the environment.

### Playbook Repository

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains all playbooks, roles, and inventory files. This is the single source of truth — no ad-hoc configuration changes should be made directly on target nodes.

### Dynamic Address Resolution

Rather than hardcoding IPs, all playbooks reference inventory variables:

| Variable Pattern | Resolves To |
|:---|:---|
| `${INVENTORY.ai-master.ip}` | Control plane address |
| `${INVENTORY.orin-nano.ip}` | Sensory hub address |
| `${INVENTORY.maynard-Z170N-Gaming-5.ip}` | Tier-1 GPU node |
| `${INVENTORY.agx-orin.ip}` | Tier-2 deep reasoning node |

This means if a node's IP changes (DHCP renewal, network reconfiguration), only `inventory.json` needs updating — all playbooks automatically pick up the change.

### Drift Monitoring Integration

The drift detection system integrates with the Raphael AI control plane. The `build_system_prompt()` function in `lab-runner/tools/__init__.py` assembles cluster state into the AI's context, including per-node drift status. This gives Raphael visibility into whether the cluster matches its declared state, enabling intelligent recommendations for remediation.

### Deployment Workflow

1. **Declare** desired state in `profile_infra.yaml`
2. **Update** `inventory.json` if addresses changed
3. **Review** playbooks in `homelab-iac`
4. **Execute** Ansible playbook from `ai-master`
5. **Verify** drift status — nodes should report `SYNCED`

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where responses are grounded in retrieved documents from a vector database. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **STT** | Speech-to-Text — converting audio input into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **DRIFT** | A state flag indicating that a node's declared configuration doesn't match what's actually running. |
| **SYNCED** | A state flag indicating that a node's declared configuration matches its actual running state. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target nodes. |
| **Inventory** | The Ansible configuration file (`inventory.json`) that maps hostnames to connection details. |
| **Control Plane** | The node responsible for orchestration and management, not heavy workloads. |
| **3-State Model** | The architecture pattern tracking `defined`, `detected`, and `future` roles per node. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 04:53 PM EST.*
