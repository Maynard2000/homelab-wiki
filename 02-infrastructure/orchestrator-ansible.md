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

### Core Configuration Files

| File | Purpose |
|:---|:---|
| `inventory.json` | Host-to-IP mapping, connection details |
| `profile_infra.yaml` | Role slots, service assignments, infra profiles |
| `ARCHITECTURE.md` | Canonical architecture documentation |

### Cluster 3-State Drift Detection

The provisioning system evaluates each node across three dimensions:

1. **Defined Roles** — what the configuration declares a node should be running.
2. **Detected Roles** — what is actually observed running on the node.
3. **Future Roles** — planned or upcoming role assignments not yet active.

Drift detection logic compares defined vs. detected roles and services. When `defined_roles ≠ detected_roles` or `defined_services ≠ detected_services`, the node is flagged `DRIFT`. When all match, the node is `SYNCED`. This status is surfaced in the Raphael system prompt via the `lab-runner` tooling, which iterates over all nodes and generates a status report:

```
- hostname [SYNCED]: defined_roles=..., detected_roles=..., future_roles=...
```

This gives the Raphael control plane real-time visibility into infrastructure health without manual inspection.

### Service Assignments by Node

The `orin-nano` node carries the densest service load:

- **`raphael-router`** — fast triage and request routing
- **`raphael-stt` / `raphael-tts`** — speech-to-text and text-to-speech
- **`raphael-rag`** — retrieval-augmented generation pipeline
- **Qdrant** — vector database for embeddings
- **OtterWiki** — wiki service
- **NFS** — network file sharing

The GPU nodes (`maynard-Z170N-Gaming-5` and `agx-orin`) both run `llama-server` but at different tiers — the Z170N handles fast code/ops tasks while the AGX Orin handles high-context deep reasoning workloads.

---

## Deployment & Wiring

### Ansible Execution Model

All infrastructure changes flow through explicit Ansible playbook runs from `ai-master`. The system enforces a **no-automatic-halt** policy: the controller never pauses or blocks on its own. If a change is needed, it must be initiated and approved via a deliberate playbook invocation.

### Playbook Repository

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains all playbooks, roles, and configuration templates. This is the canonical source — any manual changes made directly on target nodes will be flagged as `DRIFT` on the next evaluation cycle and corrected on the next playbook run.

### Dynamic Address Resolution

Playbooks reference nodes by hostname variable rather than IP. For example:

- `${INVENTORY.ai-master.ip}` resolves to the current IP of `ai-master`
- `${INVENTORY.orin-nano.ip}` resolves to the current IP of `orin-nano`

This means DHCP changes or hardware swaps require only an update to `inventory.json` — no playbook edits needed.

### Integration with Raphael Control Plane

The `lab-runner` tooling reads node state and feeds the Cluster 3-State summary into Raphael's system prompt via `build_system_prompt()`. This allows the AI control plane to reason about infrastructure state, detect drift, and recommend corrective actions — all grounded in the live Ansible inventory.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|:---|:---|
| **Ansible** | An open-source automation tool for configuring and managing systems using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing infrastructure through machine-readable definition files rather than manual processes. |
| **NFS** | Network File System — a protocol allowing remote systems to access files over a network as if locally attached. |
| **RAG** | Retrieval-Augmented Generation — an AI pattern where retrieved documents augment the model's context for better answers. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized processor optimized for parallel computation, used here for AI inference. |
| **DRIFT** | Status flag indicating a node's defined configuration does not match its detected running state. |
| **SYNCED** | Status flag indicating a node's defined configuration matches its detected running state. |
| **Cluster 3-State** | The model of tracking each node across defined roles, detected roles, and future roles to manage infrastructure lifecycle. |
| **Playbook** | An Ansible file containing ordered tasks/roles to execute against target hosts. |
| **Inventory** | The Ansible mapping of hostnames to connection details (IPs, credentials, groups). |
| **Vector Database** | A database optimized for storing and querying high-dimensional embeddings (e.g., Qdrant). |
| **Inference** | Running a trained AI model to produce outputs (text, classifications, etc.) from inputs. |

---
*Curated by Raphael from Git + RAG on 2026-12-17 01:56 AM EST.*
