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

1. **Defined Roles** — what the node *should* be running per `profile_infra.yaml`.
2. **Detected Roles** — what the node is *actually* running (gathered at runtime).
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift is computed by comparing defined vs. detected roles and services. If either comparison diverges, the node is flagged `DRIFT`; otherwise it's `SYNCED`. This logic is implemented in the `lab-runner` tooling:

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

This gives the Raphael control plane real-time visibility into infrastructure health without manual auditing.

### Key Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Hostname-to-IP mapping, SSH connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — RAG pipeline with Qdrant vector store
- **OtterWiki** — wiki rendering service
- **NFS** — network file sharing

Both `maynard-Z170N-Gaming-5` and `agx-orin` run `llama-server` for GPU inference, differentiated by tier: Tier-1 handles fast code and ops tasks, while Tier-2 handles high-context deep reasoning and vision/ML offload.

---

## Deployment & Wiring

### Ansible Execution Model

All provisioning flows through the `homelab-iac` repository on `ai-master`. The deployment model enforces a **manual approval gate**:

- Playbooks are authored and reviewed in the repository.
- Execution requires explicit Ansible playbook invocation — there is no automatic halt or auto-remediation.
- This design prevents runaway automation from destabilizing the cluster.

### Dynamic Address Resolution

Playbooks reference nodes via inventory variables rather than hardcoded IPs:

```yaml
host: "${INVENTORY.orin-nano.ip}"
```

This means if a node's IP changes (e.g., DHCP renewal), only `inventory.json` needs updating — all playbooks, role assignments, and service references automatically resolve to the new address.

### Drift Monitoring Integration

The `lab-runner` tooling reads node state and feeds drift status into the Raphael control plane's system prompt builder. This allows the AI assistant to be aware of infrastructure state when answering operational questions or suggesting remediation steps.

### Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- Playbooks for each role slot
- Role definitions referenced by `profile_infra.yaml`
- Inventory files for dynamic resolution
- Architecture documentation (`ARCHITECTURE.md`)

The separation between the control plane (`raphael-web` on `ai-master`) and the provisioning layer (`homelab-iac`) ensures that infrastructure changes don't interfere with the AI assistant's operation, and vice versa.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for provisioning, configuration management, and application deployment. Uses YAML-based playbooks. |
| **NFS** | Network File System — a protocol allowing a node to share files/directories over the network for other nodes to mount. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where a language model retrieves relevant documents from a vector store before generating a response. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **ML** | Machine Learning — a subset of AI focused on training models to make predictions or decisions from data. |
| **IP** | Internet Protocol address — a unique numerical label assigned to each device on a network (e.g., `192.168.1.x`). |
| **SSH** | Secure Shell — a protocol for securely accessing and controlling remote machines over a network. |
| **YAML** | "YAML Ain't Markup Language" — a human-readable data serialization format commonly used for configuration files. |
| **Drift** | A state mismatch between what infrastructure *should* be (defined) and what it *is* (detected). Indicates configuration divergence. |
| **SYNCED** | The opposite of drift — defined and detected states match, meaning the node is in its expected configuration. |
| **Control Plane** | The node responsible for orchestration, decision-making, and management of other nodes — here, `ai-master`. |
| **Vector Store (Qdrant)** | A specialized database optimized for storing and searching high-dimensional vectors, used for semantic similarity search in RAG pipelines. |
| **Playbook** | An Ansible file containing a list of tasks/roles to execute on target hosts, written in YAML. |
| **Inventory** | An Ansible concept — a file (here `inventory.json`) listing target hosts, their addresses, and connection parameters. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 10:51 PM EST.*
