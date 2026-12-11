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
- Creates the install directory `/opt/raphael-mapper`.
- Builds a Python virtual environment.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a **systemd** unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed date (deterministic build).
- Writes a self-contained Python HTTP server (`/opt/piper/server.py`) that:
  - Loads the Piper ONNX voice model via `onnxruntime` with `CPUExecutionProvider`.
  - Converts text → IPA phonemes using `espeak-ng`.
  - Maps phonemes to model IDs using the model's `phoneme_id_map`.
  - Applies custom **DSP** (Digital Signal Processing): a +4% pitch lift and an 11 ms harmonic shimmer at 18% wet mix for a distinctive "Raphael" voice character.
  - Synthesizes WAV audio with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Exposes a `/health` endpoint and a synthesis endpoint via `ThreadingHTTPServer`.
- Uses privilege escalation via `doas` or `sudo` (auto-detected).

**Data flow:** Text input → `espeak-ng` (IPA) → phoneme ID mapping → ONNX inference → DSP post-processing → PCM → WAV bytes → HTTP response.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts from `orin-nano` back to the control node:

- `curate_refs.py` — curates reference audio clips for TTS training.
- `filter_pure_sage.py` — filters audio samples to isolate "pure sage" (clean) recordings.

This is a **read-only** diagnostic playbook; it does not modify the target.

---

## Node & Role Summary

| Node (`IP`) | Role | Key Services |
|---|---|---|
| `ai-master` | Control plane | Raphael control plane (`raphael-web`), Ansible controller |
| `orin-nano` | Edge compute | `raphael-mapper` (port 8003), TTS dataset curation |
| `worker-01` | Worker | Raphael TTS voice synthesis server |
| `sandbox-pi` (`192.168.1.99`) | Sandbox | Container testing, staging playbooks |

---

## Deployment Patterns & Conventions

- **Privilege escalation:** Playbooks use `become: true` or auto-detect `doas`/`sudo` via `command -v`.
- **Idempotency:** The `creates` parameter on venv creation prevents redundant rebuilds.
- **Systemd integration:** Services are installed as systemd units with `Restart=always` and `RestartSec=3` for resilience.
- **Hardware-agnostic design:** Playbooks use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) per `SKILLS.md` conventions.
- **Inventory source of truth:** `profile_infra.yaml` is declarative for roles; `~/homelab-iac/hardware/<node>.yaml` is the sole source of truth for hardware specs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo is IaC — all server configuration is declarative and version-controlled, not manual. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a tool that parses code into ASTs using `tree-sitter`, enabling structural analysis of repositories. |
| **TTS** | Text-to-Speech | The `deploy_tts.yml` playbook builds a custom voice synthesis pipeline so Raphael can speak with a tuned, branded voice. |
| **DSP** | Digital Signal Processing | The TTS server applies pitch shifting and harmonic shimmer (echo) to shape the voice character — pure DSP post-processing. |
| **SSH** | Secure Shell | All Ansible playbooks connect to remote nodes over SSH using a dedicated Ed25519 key. |
| **YAML** | YAML Ain't Markup Language | The configuration and data-serialization format

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:06 PM EST.*
