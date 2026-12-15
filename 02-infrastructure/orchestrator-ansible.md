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

The provisioning system evaluates every node against three state dimensions:

| State Dimension | Meaning |
|:---|:---|
| **Defined Roles** | What the node *should* be running per `profile_infra.yaml` |
| **Detected Roles** | What the node *is actually* running (probed at runtime) |
| **Future Roles** | Planned or upcoming role assignments not yet active |

Drift logic is implemented in the `lab-runner` tooling (`tools/__init__.py`). For each host, the system compares `defined` vs. `detected` for both roles and services. If either comparison diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This produces a structured status line per node:

```
- hostname [SYNCED]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This mechanism feeds directly into the Raphael control plane's system prompt via `build_system_prompt()`, giving the AI real-time awareness of infrastructure health.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |
| `tools/__init__.py` | Drift detection logic, registry, prompt builder |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation with Qdrant vector store
- **OtterWiki** — wiki service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` for LLM inference, differentiated by tier: Tier-1 handles fast code/ops tasks, while Tier-2 handles high-context deep reasoning and vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac` on `ai-master`. The execution model enforces a **no-automatic-halt** policy: the system never stops or pauses on its own. Any state change — whether a new service deployment, role reassignment, or configuration update — requires explicit playbook approval and execution.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

This means `inventory.json` is the single place to update when a node's IP changes. No playbook edits are required.

### Drift Detection Workflow

1. `profile_infra.yaml` declares what each node's roles and services *should* be.
2. At runtime, the `lab-runner` tooling probes each node to detect actual roles/services.
3. The comparison logic in `tools/__init__.py` iterates all nodes, compares `defined` vs. `detected` for roles and services independently.
4. Results are formatted as status lines and injected into the Raphael system prompt via `build_system_prompt()`.
5. Any `DRIFT` flag signals that an Ansible playbook run is needed to reconcile state.

### Registry & Prompt Integration

The `lab-runner` maintains a tool registry (`REGISTRY`) that is reloaded via `reload_registry()`. The `build_system_prompt()` function assembles available tools and infrastructure state into a structured prompt, allowing the Raphael AI to reason about cluster topology and drift status in real time.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share files over the network. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a model retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio. |
| **TLA** | Three-Letter Acronym — a shorthand abbreviation using exactly three letters. |
| **DRIFT** | A status flag indicating that a node's *defined* configuration does not match its *detected* (actual) state. |
| **SYNCED** | A status flag indicating that a node's defined and detected states are in agreement. |
| **Cluster 3-State Model** | An architecture pattern where each node is tracked across three dimensions: defined roles, detected roles, and future roles. |
| **Qdrant** | An open-source vector database used for storing and searching embeddings in RAG pipelines. |
| **LLM** | Large Language Model — the AI models (e.g., `llama-server`) that power inference on GPU nodes. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:29 AM EST.*
