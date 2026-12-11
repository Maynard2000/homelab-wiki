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
- Writes a **systemd** unit (`raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` with `Restart=always` and a 3-second restart delay.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes, ensuring idempotent redeploys.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Service path** | `/opt/piper/server.py` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python HTTP server (`ThreadingHTTPServer`) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed timestamp (`2026-12-03 01:57:24 UTC`).
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Loads the Piper ONNX voice model via `onnxruntime` (CPU provider).
  - Converts text → IPA phonemes using `espeak-ng`.
  - Applies custom **DSP** (Digital Signal Processing): a +4% pitch lift for a youthful/crystalline tone and an 11 ms harmonic shimmer at 18% wet mix.
  - Serves synthesized WAV audio over HTTP with a `/health` endpoint.
- Synthesis scales are tuned to `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).

This is a raw-module playbook (uses `ansible.builtin.raw`) rather than standard modules, reflecting the ad-hoc nature of voice tuning iterations.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts — `curate_refs.py` and `filter_pure_sage.py` — from `orin-nano` back to the control node. This enables offline review of TTS training data quality without SSH-ing into the node manually.

---

## Architecture & Node Roles

From `ARCHITECTURE.md`, the control plane runs on `ai-master` (stateless Raphael control plane, Ansible controller). Live addresses resolve dynamically from `inventory.json` and `profile_infra.yaml`. Hardware-agnostic playbooks use `ansible_facts`, filesystem `UUID=` labels, and capability checks (e.g., `command -v nvidia-smi`).

---

## Known Pitfalls & Lessons

- **Sandbox connection trap:** Play-level list syntax + `ansible_connection: local` causes execution on `ai-master` instead of SSH-ing to `sandbox-pi` (`192.168.1.99`). Fix: use standard YAML inventory structure with explicit SSH.
- **Reserved port `8080` on `sandbox-pi`:** An existing `python3` service already binds `0.0.0.0:8080`, causing `address already in use` errors when deploying containers on that port.
- **Hardware inventory separation:** Keep `profile_infra.yaml` declarative for roles/services; treat `~/homelab-iac/hardware/<node>.yaml` as the sole source of truth for hardware specs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo is IaC — all server configs are version-controlled and reproducible via Ansible playbooks. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a tool that parses code into ASTs using `tree-sitter`, enabling structural analysis of repositories. |
| **TTS** | Text-to-Speech | The `deploy_tts.yml` playbook deploys a custom voice synthesis server for Raphael's spoken responses. |
| **DSP** | Digital Signal Processing | The TTS server applies pitch shifting and harmonic shimmer — classic DSP techniques — to shape the voice character. |
| **SSH** | Secure Shell | All Ansible playbooks connect to remote nodes over SSH using a dedicated Ed25519 key. |
| **YAML** | YAML Ain't Markup Language | The configuration language used for Ansible inventories, playbooks, and variable files. |
| **API** | Application Programming Interface | The mapper service exposes a FastAPI web API on port 8003 for programmatic access. |
| **HTTP** | HyperText Transfer Protocol | Both the mapper (FastAPI/Uvicorn) and TTS server expose HTTP endpoints for requests. |
| **WAV** |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:20 PM EST.*
