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

## Configuration & Components

### Inventory & Profile Files

The two-file configuration pattern is the backbone of the provisioning system:

**`inventory.json`** provides the network topology. Each host entry maps a hostname to its IP address, SSH connection parameters, and any host-specific variables. Playbooks reference hosts by hostname and resolve IPs at runtime via `${INVENTORY.<hostname>.ip}` variable interpolation — never by literal address.

**`profile_infra.yaml`** declares the desired state of every node. It contains:

- **Role definitions** — which services and workloads each node is responsible for.
- **Service assignments** — which systemd units or containers should be active.
- **Infrastructure profiles** — hardware-specific tuning (GPU passthrough, memory limits, etc.).

### Drift Detection

The `lab-runner` tooling reads the inventory and profile data to compute a per-node drift status. For each host, it compares:

- `roles.defined` vs. `roles.detected`
- `services.defined` vs. `services.detected`

If either pair diverges, the node is flagged `DRIFT`. If both match, it is `SYNCED`. This status is surfaced in the Raphael system prompt so the AI assistant always knows the current cluster health.

### Role Slot Details

Each node occupies a specific role slot with clearly bounded responsibilities:

- **`ai-master`** — Stateless control plane. Runs `raphael-web` (the Raphael interface) and serves as the Ansible controller. No heavy compute workloads.
- **`orin-nano`** — The sensory and retrieval hub. Hosts `raphael-router` for fast triage, `raphael-stt`/`raphael-tts` for speech, Qdrant vector database with `raphael-rag`, OtterWiki, and NFS exports.
- **`maynard-Z170N-Gaming-5`** — Tier-1 fast tactician. Runs `llama-server` for bare-metal GPU inference on fast code and ops tasks.
- **`agx-orin`** — Tier-2 deep strategist. Runs `llama-server` for high-context deep reasoning, maintains a Qdrant/RAG mirror, and handles vision/ML offload.

## Deployment & Wiring

### Playbook Execution Model

All infrastructure changes flow through Ansible playbooks in `~/homelab-iac`. The execution model enforces a strict approval gate:

1. **No automatic halt** — the system never stops itself. Changes are never applied without explicit playbook invocation.
2. **Explicit approval** — the operator (or Raphael, on operator instruction) triggers the playbook run.
3. **Dynamic resolution** — playbooks pull host addresses and role assignments from `inventory.json` and `profile_infra.yaml` at runtime, eliminating stale references.

### Variable Interpolation

Host addresses are never hardcoded. Playbooks use the pattern `${INVENTORY.<hostname>.ip}` to resolve addresses dynamically. This means if a node's IP changes, you update `inventory.json` once and every playbook, role, and service definition picks up the new address automatically.

### Drift Reporting Pipeline

The drift detection pipeline runs through the `lab-runner` tooling:

1. Load the node registry from inventory and profile files.
2. For each host, compare defined vs. detected roles and services.
3. Emit a status line per node: `hostname [SYNCED]` or `hostname [DRIFT]`.
4. Inject the cluster state summary into the Raphael system prompt via `build_system_prompt()`.

This gives Raphael real-time awareness of cluster topology and health without requiring manual status checks.

### Service Deployment

Services are deployed per-node based on their role slot assignments in `profile_infra.yaml`. Key services include:

- `raphael-web` on `ai-master` — the control plane interface.
- `raphael-router` on `orin-nano` — fast triage routing.
- `raphael-stt` / `raphael-tts` on `orin-nano` — speech processing.
- `raphael-rag` + Qdrant on `orin-nano` — primary vector store and retrieval.
- `llama-server` on `maynard-Z170N-Gaming-5` — Tier-1 GPU inference.
- `llama-server` on `agx-orin` — Tier-2 deep reasoning.

Each service is tied to its node's role definition, so reassigning a role in `profile_infra.yaml` automatically shifts the deployment target on the next playbook run.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Plain-English Definition |
|:---|:---|
| **Ansible** | An open-source automation tool that configures and deploys software across multiple servers using declarative YAML playbooks. |
| **IaC** | Infrastructure as Code — managing servers and networks through machine-readable definition files rather than manual setup. |
| **RAG** | Retrieval-Augmented Generation — a technique where an AI model fetches relevant documents from a knowledge base before generating a response. |
| **NFS** | Network File System — a protocol that lets one computer share files and directories over a network so other computers can access them. |
| **STT** | Speech-to-Text — converting spoken audio into written text. |
| **TTS** | Text-to-Speech — converting written text into spoken audio output. |
| **GPU** | Graphics Processing Unit — a specialized chip optimized for parallel math, used here for AI model inference. |
| **ML** | Machine Learning — a branch of AI where systems learn patterns from data rather than following explicit rules. |
| **DRIFT** | A status flag meaning a node's actual configuration differs from its intended (defined) configuration. |
| **SYNCED** | A status flag meaning a node's actual configuration matches its intended configuration. |
| **Qdrant** | An open-source vector database used to store and search embeddings for RAG retrieval. |
| **Systemd** | The init system and service manager on Linux that starts, stops, and monitors background services. |
| **Playbook** | An Ansible file (written in YAML) that describes a set of tasks to automate on target hosts. |
| **Control Plane** | The node responsible for orchestration and management, as opposed to running heavy workloads. |
| **3-State

---
*Curated by Raphael from Git + RAG on 2026-12-14 03:33 AM EST.*
