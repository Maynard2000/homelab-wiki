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
- Creates the install directory `/opt/raphael-mapper` owned by that user.
- Builds a Python virtual environment and installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, and `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always` / `RestartSec=3`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes, ensuring idempotent redeployment.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed date (for reproducible dataset alignment).
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Loads the Piper ONNX model via `onnxruntime` with `CPUExecutionProvider`.
  - Converts input text to phoneme IDs using `espeak-ng` (IPA mode).
  - Applies custom **DSP** (Digital Signal Processing): a +4% pitch lift for a crystalline tone and an 11 ms harmonic shimmer at 18% wet mix.
  - Synthesizes WAV audio with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Exposes a `/health` endpoint and a synthesis endpoint via `ThreadingHTTPServer`.

**Key detail:** This playbook uses `raw` module with a heredoc to push the entire server script in one shot, bypassing fact-gathering (`gather_facts: false`) for speed.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts — `curate_refs.py` and `filter_pure_sage.py` — from `orin-nano` back to the control node. This enables offline review of TTS training data quality without SSH-ing into the node manually.

---

## Node & Role Reference

| Node (`hostname` / IP) | Role |
|---|---|
| `ai-master` | Control plane — Raphael web, Ansible controller |
| `orin-nano` | AST mapper, TTS dataset curation |
| `worker-01` | TTS synthesis server |
| `sandbox-pi` (`192.168.1.99`) | Staging / container testing |

---

## Deployment Patterns & Pitfalls

- **Idempotency:** Playbooks use `creates:` guards (e.g., venv pip check) and `notify` handlers to avoid redundant restarts.
- **Privilege escalation:** `become: true` for system-level tasks; `become_user` for running pip as the service user.
- **Sandbox gotcha:** Port `8080` on `sandbox-pi` is already occupied by a `python3` service — container port mappings must avoid it.
- **Inventory hygiene:** Always use the standard YAML `all → children` structure; never mix play-level list syntax with `ansible_connection: local`.
- **Hardware truth:** `~/homelab-iac/hardware/<node>.yaml` is the sole source of truth for hardware specs; `profile_infra.yaml` stays declarative for roles and intended services.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is provisioned declaratively via Ansible playbooks — no manual SSH configuration. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a service that parses code into ASTs using `tree-sitter` for structural analysis. |
| **TTS** | Text-to-Speech | `deploy_tts.yml` stands up a custom voice synthesis server with tuned DSP for Raphael's voice output. |
| **DSP** | Digital Signal Processing | The TTS server applies pitch shifting and harmonic shimmer — core DSP techniques applied in pure NumPy. |
| **SSH** | Secure Shell | All Ansible playbooks connect to remote nodes over SSH using a dedicated Ed25519 key. |
| **YAML** | YAML Ain't Markup Language | The configuration and inventory format used throughout Ansible (`hosts.yml`, `profile_infra.yaml`). |
| **API** | Application Programming Interface | The mapper exposes a FastAPI web API; the TTS server exposes HTTP endpoints. |
| **WAV** | Waveform Audio File Format | The TTS server outputs

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 07:20 AM EST.*
