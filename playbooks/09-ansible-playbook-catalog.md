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
- Installs dependencies: `fastapi`, `uvicorn`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a **systemd** unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook uses a `raw` module with privilege escalation (`doas` or `sudo`) to:

- Set the system clock to a fixed date (deterministic build).
- Write a self-contained `server.py` that loads a Piper ONNX model via `onnxruntime`.
- Convert input text to phoneme IDs using `espeak-ng` IPA output.
- Apply custom DSP post-processing: +4% pitch lift, 11 ms harmonic shimmer (18% wet mix).
- Tune synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Serve WAV audio over HTTP with a `/health` endpoint.

**Data flow:** Text → `espeak-ng` → phoneme IDs → ONNX inference → DSP → PCM → WAV bytes → HTTP response.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node. This enables offline review of TTS training data quality without SSH-ing into the node manually.

---

## Node & Role Summary

| Node (`IP`) | Role | Key Services |
|---|---|---|
| `ai-master` | Control plane | Raphael web, Ansible control |
| `orin-nano` | Edge compute | `raphael-mapper` (:8003), TTS dataset |
| `worker-01` | Worker | `piper` TTS server |
| `sandbox-pi` (`192.168.1.99`) | Sandbox | Container experiments |

---

## Deployment Patterns & Conventions

- **Idempotency:** Playbooks use `creates:` guards (e.g., venv pip check) and `state: directory` to avoid redundant work.
- **Privilege escalation:** `become: true` for system-level tasks; `become_user` for running as service accounts.
- **Service management:** All long-running services are managed via **systemd** units with `Restart=always` and `WantedBy=multi-user.target`.
- **Hardware awareness:** Per `SKILLS.md`, playbooks should use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) rather than hardcoded paths.
- **Inventory source of truth:** `profile_infra.yaml` declares roles; `~/homelab-iac/hardware/<node>.yaml` is the sole source of truth for hardware specs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo treats server configuration as version-controlled code, enabling reproducible deploys. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a tool that parses code into ASTs using `tree-sitter`, enabling structural analysis of repositories. |
| **TTS** | Text-to-Speech | The `deploy_tts.yml` playbook builds a custom voice synthesis pipeline so Raphael can speak responses aloud. |
| **DSP** | Digital Signal Processing | Post-processing (pitch shift, shimmer) applied to raw TTS audio to achieve the "Raphael voice" character. |
| **SSH** | Secure Shell | All Ansible connections use SSH with a dedicated Ed25519 key for authenticated remote execution. |
| **YAML** | YAML Ain't Markup Language | The configuration format for Ansible inventories, playbooks, and variable files. |
| **ONNX** | Open Neural Network Exchange | The model format used by Piper TTS; allows portable CPU inference without GPU dependencies. |
| **PCM** | Pulse-Code Modulation | Raw audio representation before WAV encoding; the TTS server converts float arrays to 16-bit PCM bytes. |
| **WAV** | Waveform Audio File Format | Container format for synthesized speech output served over HTTP. |
| **systemd** | System Daemon | Linux init system; all deployed

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:32 AM EST.*
