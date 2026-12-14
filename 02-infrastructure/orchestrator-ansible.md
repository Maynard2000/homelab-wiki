# Orchestrator Ansible & Provisioning Roles

## Purpose & Architecture

The homelab's provisioning layer is driven by **Ansible**, orchestrated from the control plane node `ai-master` (`~/homelab-iac`). This repository serves as the single source of truth for infrastructure state across all cluster nodes. The architecture follows a **Cluster 3-State model**: every node is evaluated for **defined roles**, **detected roles**, and **future roles**, with drift flagged as `DRIFT` when defined and detected states diverge, or `SYNCED` when they match.

The Ansible controller on `ai-master` is intentionally **stateless** — it hosts the Raphael control plane (`raphael-web`) and the `homelab-iac` playbook repository, but does not itself serve as a target for heavy workloads. All live addresses and hardware specs resolve dynamically from two key files:

- **`inventory.json`** — maps hostnames to IP addresses and connection details.
- **`profile_infra.yaml`** — defines role slots, service assignments, and infrastructure profiles.

This dynamic resolution means no hardcoded IPs or stale references exist in playbooks. The system is designed so that **no automatic halt** ever occurs — changes require explicit [Ansible](/glossary#ansible) playbook approval before execution.

### Node Role Slots

| Node / Role Slot | Active Hostname | Primary Responsibilities |
|:---|:---|:---|
| Control Plane | `ai-master` | Raphael control plane (`raphael-web`), Ansible controller |
| Sensory & RAG Hub | `orin-nano` | Router (`raphael-router`), STT/TTS, Qdrant, NFS |
| Tier-1 Fast Tactician | `maynard-Z170N-Gaming-5` | Bare-metal GPU inference (`llama-server`) |
| Tier-2 Deep Strategist | `agx-orin` | Deep reasoning, RAG mirror, vision/ML offload |

### Drift Detection Logic

The `lab-runner` tooling reads the inventory and profile files at runtime to produce a live status report. For each host, it compares:

- `roles.defined` vs. `roles.detected`
- `services.defined` vs. `services.detected`

If either pair mismatches, the node is flagged `DRIFT`; otherwise it is `SYNCED`. This report is injected into the system prompt context so Raphael always has an accurate picture of cluster state before taking action.

---

## Configuration & Components

### Inventory & Profile Files

The two-file pattern separates **identity** from **intent**:

| File | Purpose | Key Contents |
|:---|:---|:---|
| `inventory.json` | Identity & addressing | Hostnames, IPs, SSH details |
| `profile_infra.yaml` | Role & service intent | Defined roles, services, profiles |

Address variables in playbooks use the pattern `${INVENTORY.<hostname>.ip}`, ensuring that a node's IP can change without touching any playbook logic. The `profile_infra.yaml` file is the authoritative declaration of what each node *should* be doing — it is the "defined" side of the drift equation.

### Role Definitions by Node

Each node slot carries a specific set of services:

- **`ai-master`** — `raphael-web` (control plane UI/API), Ansible controller role.
- **`orin-nano`** — `raphael-router` (fast triage), `raphael-stt`/`raphael-tts` (speech), `raphael-rag` with Qdrant vector store, OtterWiki, NFS exports.
- **`maynard-Z170N-Gaming-5`** — `llama-server` for fast code & ops tasks (Tier-1 inference).
- **`agx-orin`** — `llama-server` for high-context deep reasoning, Qdrant/RAG mirror, vision/ML offload.

### Playbook Repository Structure

The `homelab-iac` repository at `~/homelab-iac` on `ai-master` contains:

- **`ARCHITECTURE.md`** — canonical architecture documentation (referenced as `DIR-006`, `DIR-008`).
- **Playbooks** — Ansible playbooks for provisioning, configuration, and drift remediation.
- **Inventory & profile files** — the dynamic resolution sources described above.

All infrastructure changes flow through this repository. There is no out-of-band configuration; every change is version-controlled and reproducible.

---

## Deployment & Wiring

### Execution Model

Ansible runs exclusively from `ai-master`. The controller pushes configurations to target nodes over SSH using the connection details in `inventory.json`. The workflow is:

1. **Define** desired state in `profile_infra.yaml`.
2. **Run** the appropriate Ansible playbook from `~/homelab-iac`.
3. **Verify** drift status via the `lab-runner` tooling, which compares defined vs. detected roles and services.
4. **Remediate** any `DRIFT` nodes by re-running playbooks.

### Safety Guarantees

- **No automatic halt**: The system never stops itself. Changes require explicit playbook approval — there is no automatic safety shutdown that could interrupt operations unexpectedly.
- **Stateless controller**: `ai-master` does not run heavy workloads, reducing the blast radius of any provisioning error.
- **Dynamic addressing**: No hardcoded IPs anywhere in playbooks, eliminating stale-reference failures.

### Integration with Raphael

The `lab-runner` Python tooling (`lab-runner/tools/__init__.py`) loads the inventory and profile data at runtime via `reload_registry()`. It builds a system prompt that includes the Cluster 3-State Architecture report, giving Raphael real-time awareness of which nodes are `SYNCED` and which are `DRIFT`. This closes the loop between provisioning state and AI-assisted operations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and manages servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through code and config files rather than manual setup. |
| **DRIFT** | A status flag meaning a node's *actual* configuration doesn't match its *declared* configuration. |
| **SYNCED** | A status flag meaning a node's actual configuration matches its declared configuration. |
| **3-State Model** | The pattern of tracking each node's *defined* roles, *detected* roles, and *future* roles to catch configuration drift. |
| **NFS** | Network File System — a protocol for sharing files over a network between machines. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents before answering, improving accuracy. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG pipelines. |
| **STT / TTS** | Speech-to-Text / Text-to-Speech — converting spoken audio to text and vice versa. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, used here for AI inference. |
| **SSH** | Secure Shell — the encrypted protocol used for remote server access and Ansible connections. |
| **Playbook** | An Ansible file (YAML) that describes a set of tasks to automate on target machines. |
| **Inventory** | The Ansible file listing all managed hosts, their addresses, and connection parameters. |
| **Profile** | A declarative description of what role and services a node should run. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 06:27 AM EST.*
