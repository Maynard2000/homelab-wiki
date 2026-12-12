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
- Creates the install directory at `/opt/raphael-mapper` owned by that user.
- Builds a Python virtual environment and installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, and `tinycss2`.
- Copies application source from `files/raphael-mapper/` into the install directory.
- Writes a systemd unit (`raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` with `Restart=always` and `RestartSec=3`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file changes, ensuring zero-downtime redeploys.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |
| **DSP pipeline** | Pitch lift +4%, 11 ms harmonic shimmer (18% wet) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed date (idempotent tuning anchor).
- Writes a self-contained Python HTTP server (`/opt/piper/server.py`) that:
  - Loads a Piper ONNX voice model via `onnxruntime` with `CPUExecutionProvider`.
  - Converts input text to phoneme IDs using `espeak-ng` with IPA output.
  - Runs inference with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Applies a custom DSP chain: +4% pitch lift for a crystalline tone, plus an 11 ms delay-line shimmer at 18% wet mix.
  - Outputs raw PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for monitoring.

**Data flow:** HTTP GET with text → espeak-ng phonemization → ONNX inference → DSP post-processing → WAV bytes returned to caller.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node using `ansible.builtin.fetch`. This is used to review and iterate on TTS training data quality without SSH-ing into the node manually.

---

## Node & Role Summary

| Node (`IP`) | Primary Playbook Targets |
|---|---|
| `ai-master` | Ansible control plane; hosts `inventory.ini` |
| `orin-nano` | `deploy_mapper.yml`, `inspect-tts-env.yml` |
| `worker-01` | `deploy_tts.yml` |
| `sandbox-pi` (`192.168.1.99`) | Sandbox staging; container tests |

---

## Deployment Patterns & Conventions

- **Idempotency:** Playbooks use `creates:` guards on venv creation and `daemon_reload: true` to ensure safe re-runs.
- **Privilege escalation:** `become: true` at play level for system-level tasks; `become_user` for service-user isolation.
- **Service management:** All long-running services use systemd units with `Restart=always` for self-healing.
- **Hardware awareness:** Per `SKILLS.md`, playbooks should be hardware-agnostic—using `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) rather than hardcoded paths.
- **Inventory source of truth:** `profile_infra.yaml` declares roles and intended services; `~/homelab-iac/hardware/<node>.yaml` is the sole source of truth for hardware specs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo treats server configuration as version-controlled code, enabling reproducible deploys and audit trails. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a service that parses source code into ASTs using `tree-sitter`, enabling automated code analysis and web contract mapping. |
| **TTS** | Text-to-Speech | `deploy_tts.yml` provisions a custom voice synthesis server with tuned DSP, giving Raphael a distinct vocal identity. |
| **DSP** | Digital Signal Processing | The TTS server applies pitch shifting and delay-line shimmer—core DSP techniques—to shape the output voice character. |
| **ONNX** | Open Neural Network Exchange | The TTS model is exported in ONNX format, allowing portable CPU inference via `onnxruntime` without GPU dependencies. |
| **SSH** | Secure Shell | All Ansible communication uses SSH with a dedicated Ed25519 key for secure, authenticated remote execution. |
| **YAML** | YAML Ain't Markup Language | The configuration and

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:45 PM EST.*
