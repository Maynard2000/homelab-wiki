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

### The 3-State Drift Detection Model

The `lab-runner` tooling reads node configuration from `profile_infra.yaml` and compares each node's **defined** state against its **detected** state. The logic is straightforward:

```python
drift = "DRIFT" if (
    r.get("defined") != r.get("detected") or
    s.get("defined") != s.get("detected")
) else "SYNCED"
```

Each node produces a status line like:

```
- ai-master [SYNCED]: defined_roles=[control-plane], detected_roles=[control-plane], future_roles=[]
```

This means the system continuously audits whether a node is running the roles assigned to it. A `DRIFT` flag indicates that either roles or services have diverged from the declared profile — prompting manual review and playbook re-application.

### Key Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname → IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Raphael Service Assignments by Node

- **`ai-master`**: `raphael-web` (control plane UI/API)
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (voice), `raphael-rag` (retrieval), Qdrant vector store, OtterWiki, NFS exports
- **`maynard-Z170N-Gaming-5`**: `llama-server` (fast code & ops inference)
- **`agx-orin`**: `llama-server` (high-context deep reasoning), Qdrant/RAG mirror, vision/ML offload

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The design principle is **no automatic halt** — the system never self-terminates or blocks on its own. If a configuration change is needed, an operator must approve and execute the relevant playbook.

### Playbook Workflow

1. **Edit `profile_infra.yaml`** to declare new roles, services, or node assignments.
2. **Update `inventory.json`** if node addresses or connection parameters have changed.
3. **Run the playbook** from `ai-master` targeting the affected nodes.
4. **Verify drift status** — the 3-state model will report `SYNCED` or `DRIFT` for each node post-run.

### Address Resolution

All playbooks reference nodes via inventory variables rather than raw IPs:

```yaml
host: "${INVENTORY.orin-nano.ip}"
```

This pattern ensures that if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — no playbook edits required.

### Drift Monitoring Integration

The `lab-runner` tools module (`tools/__init__.py`) loads the node registry and builds system prompts that include the Cluster 3-State summary. This means the Raphael AI itself is aware of infrastructure drift and can factor it into decision-making — for example, avoiding routing inference workloads to a node flagged as `DRIFT`.

### Safety Guarantees

- **No automatic halts**: The system is designed to never self-terminate.
- **Explicit approval required**: All changes require manual playbook execution.
- **Dynamic resolution**: No stale IPs or hardcoded references in playbooks.
- **Continuous audit**: Drift detection runs as part of the registry reload cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual processes. |
| **DRIFT** | A status flag indicating a node's actual configuration has diverged from its declared/defined configuration. |
| **SYNCED** | A status flag indicating a node's actual configuration matches its declared configuration. |
| **3-State Model** | The architecture pattern where each node tracks three states: *defined* (what it should be), *detected* (what it is), and *future* (planned changes). |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **NFS** | Network File System — a protocol allowing a machine to access files over a network as if they were local. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting voice to text and text to voice, respectively. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **Playbook** | An Ansible YAML file containing a list of tasks/roles to execute on target hosts. |
| **Inventory** | The Ansible configuration file (here `inventory.json`) listing all managed hosts and their connection details. |
| **Control Plane** | The node responsible for orchestration, decision-making, and management — not heavy computation. |
| **Stateless** | A design where a node doesn't persist critical workload state locally; it can be replaced without data loss. |
| **GPU Inference** | Running AI model predictions on a Graphics Processing Unit for speed. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:12 PM EST.*
