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

### Core Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture reference |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node *is actually* running (discovered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift logic is implemented in `lab-runner/tools/__init__.py`. For each host, the system compares `roles.defined` against `roles.detected` and `services.defined` against `services.detected`. If either pair diverges, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This produces a structured status line per node:

```
- hostname [DRIFT]: defined_roles=[...], detected_roles=[...], future_roles=[...]
```

This output feeds into the Raphael system prompt via `build_system_prompt()`, giving the AI real-time awareness of infrastructure state.

### Service Assignments by Node

- **`ai-master`**: `raphael-web` (control plane UI/API), Ansible playbook execution.
- **`orin-nano`**: `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` (retrieval-augmented generation), Qdrant vector store, OtterWiki, NFS exports.
- **`maynard-Z170N-Gaming-5`**: `llama-server` for fast code and ops tasks (Tier-1 inference).
- **`agx-orin`**: `llama-server` for high-context deep reasoning, Qdrant/RAG mirror, vision/ML offload.

### Stateless Controller Principle

The `ai-master` node never runs inference workloads or heavy services. Its role is purely orchestration — running Ansible playbooks, hosting the Raphael web interface, and maintaining the `homelab-iac` repository. This separation ensures that provisioning operations are never blocked by workload contention.

---

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks stored in `~/homelab-iac` on `ai-master`. The execution model enforces a **manual approval gate**:

- Playbooks are never auto-triggered by drift detection alone.
- A `DRIFT` flag raises awareness but does not initiate remediation.
- The operator must explicitly invoke the relevant playbook to reconcile state.

This design prevents unintended configuration changes and ensures human-in-the-loop control over all infrastructure mutations.

### Variable Resolution

Playbooks reference node addresses exclusively through inventory variables:

```yaml
${INVENTORY.orin-nano.ip}
${INVENTORY.agx-orin.ip}
${INVENTORY.maynard-Z170N-Gaming-5.ip}
```

These resolve at runtime from `inventory.json`, meaning physical network changes (new IPs, DHCP renewals) only require updating the inventory file — no playbook edits needed.

### Integration with Raphael Lab-Runner

The `lab-runner` tooling (`lab-runner/tools/__init__.py`) loads the cluster state registry via `reload_registry()` and builds structured system prompts that include:

- Node drift status lines
- Role definitions and detected states
- Service assignment summaries

This integration means Raphael's AI responses are always grounded in current infrastructure reality, not stale documentation.

### Deployment Flow Summary

1. Update `inventory.json` or `profile_infra.yaml` to reflect desired state.
2. Run drift detection (automatic via lab-runner or manual).
3. Review `DRIFT` flags for affected nodes.
4. Invoke targeted Ansible playbook to reconcile.
5. Re-run detection to confirm `SYNCED` state.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **NFS** | Network File System — a protocol allowing nodes to share directories over the network. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI retrieves relevant documents before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — specialized hardware for parallel computation, used here for AI inference. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **DRIFT** | Status flag indicating a node's defined configuration diverges from its detected (actual) state. |
| **SYNCED** | Status flag indicating a node's defined and detected states match — no action needed. |
| **Cluster 3-State Model** | The evaluation framework tracking defined roles, detected roles, and future roles per node. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions from data. |
| **API** | Application Programming Interface — a set of protocols for building and integrating software. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **YAML** | Yet Another Markup Language — a human-readable data serialization format used in Ansible playbooks. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 01:37 PM EST.*
