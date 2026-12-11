# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven **IaC** (Infrastructure as Code) collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

---

## Global Configuration

| Setting | Value | Source |
|---|---|---|
| Default inventory | `/home/maynard/homelab-iac/inventory.ini` | `ansible.cfg` |
| Remote user | `maynard` | `ansible.cfg` |
| Host key checking | Disabled | `ansible.cfg` |
| SSH key (sandbox) | `/home/maynard/.ssh/id_ed25519_homelab` | `LESSONS.md` |

The sandbox inventory (`/home/maynard/.hermes/inventories/sandbox/hosts.yml`) uses a standard `all → children → sandbox / appliance` YAML structure with SSH connections. A known pitfall: play-level list syntax combined with `ansible_connection: local` can cause playbooks to execute locally on `ai-master` instead of SSH-ing to the target at `.99`. Always verify with:

```bash
ansible -i /home/maynard/.hermes/inventories/sandbox/hosts.yml sandbox -m ping
```

---

## Playbook Catalog

### 1. `deploy_mapper.yml` — Raphael AST Repo & Web Contract Mapper

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Service name** | `raphael-mapper` |
| **Port** | `8003` |
| **Install directory** | `/opt/raphael-mapper` |
| **Service user** | `raphael` (system user, no login shell) |
| **Runtime** | Python venv → Uvicorn serving FastAPI |

**What it does:** Deploys a FastAPI web application that performs **AST** (Abstract Syntax Tree) analysis and web contract mapping. The playbook:

- Creates a dedicated system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Registers a **systemd** unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

Handlers reload systemd and restart the service on file changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook uses a `raw` module with privilege escalation (`doas`/`sudo`) to:

- Write a self-contained Python HTTP server (`/opt/piper/server.py`) that loads a Piper ONNX model via `onnxruntime`.
- Convert input text to phoneme IDs using `espeak-ng` IPA output mapped through the model's phoneme ID map.
- Apply custom **DSP** (Digital Signal Processing): a +4% pitch lift for a youthful/crystalline tone, plus an 11 ms harmonic shimmer at 18% wet mix.
- Tune synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Output raw PCM wrapped in a WAV header, served over HTTP with a `/health` endpoint.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Inspection

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Dataset root** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node for local review. This supports the TTS training pipeline by allowing offline analysis of reference audio curation logic.

---

### 4. `tune-agx-architect.yml` — AGX-Orin Architect Tuning

| Property | Detail |
|---|---|
| **Target host** | `agx-orin` |
| **Purpose** | Tune LLM inference context and tool scoping |

**What it does:** Recent commits show this playbook manages:

- **Active context limit** synced to `32768` tokens for the AGX Orin node.
- **Lean scoped tool sets** to reduce prefill latency and unified RAM pressure — the node uses `core_ro` (read-only core tools) scoping instead of the full tool prefix used on 64K-context nodes.
- **Tier-aware tool scoping**: static full tool prefix on 64K nodes, lean core scoping on 8K nodes.
- Includes `find_tool` in the `capability_gate` base role scoping and as a meta-tool for tier-aware static/lean tool selection.

---

## Deployment Flow & Wiring

All playbooks follow a consistent pattern:

1. **Inventory resolution** — Ansible reads `inventory.ini` (or sandbox `hosts.yml`) to resolve target hosts by group name (`orin-nano`, `worker-01`, `agx-orin`).
2. **Privilege escalation** — Playbooks use `become: true` or inline `doas`/`sudo` for root-level tasks (user creation, systemd unit installation, package setup).
3. **Idempotent execution** — Tasks use `creates:` guards, `state: directory`, and `notify`/`handler` patterns to ensure safe re-runs.
4. **Verification** — Run `--check --diff` before any apply (per DIR-007 policy). Always ping the target first.

**Data flow summary:**

- `deploy_mapper.yml` → `orin-nano` → FastAPI on port `8003` (AST analysis API)
- `deploy_tts.yml` → `worker-01` → HTTP TTS server (voice synthesis)
- `inspect-tts-env.yml` → `orin-nano` → fetches scripts to control node (offline analysis)
- `tune-agx-architect.yml` → `agx-orin` → LLM context/tool configuration

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo is IaC — all server configs are declarative code, not manual SSH sessions. |
| **AST** | Abstract Syntax Tree | The mapper service parses source code into ASTs using `tree-sitter` to analyze repo structure and web contracts. |
| **TTS** | Text-to-Speech | The `deploy_tts.yml` playbook deploys a voice synthesis server using a Piper ONNX model. |
| **DSP** | Digital Signal Processing | The TTS server applies pitch shifting and harmonic shimmer via Num

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 11:00 PM EST.*
