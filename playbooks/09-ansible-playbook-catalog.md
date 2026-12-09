# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes. All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

**What it does:** Deploys a FastAPI web application that performs AST (Abstract Syntax Tree) analysis and web contract mapping. The playbook:

- Creates a dedicated system user `raphael` with `/usr/sbin/nologin` shell.
- Sets up a Python virtual environment at `/opt/raphael-mapper/venv`.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Installs a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered on file or unit changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` with ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server tuned for the "Raphael" voice persona. Key characteristics:

- Uses `espeak-ng` for IPA phoneme generation, then feeds phoneme IDs into a Piper ONNX model via `onnxruntime`.
- Applies custom DSP: +4% pitch lift for a crystalline tone, plus an 11 ms harmonic shimmer (18% wet mix) for a signature "Voice of the World" effect.
- Synthesis scales are tuned for a deadpan, crisp delivery: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.
- Outputs 16-bit mono WAV with a hand-crafted RIFF header.
- Exposes a `/health` endpoint for monitoring.

The playbook uses `gather_facts: false` and a `raw` module with a heredoc to push the entire `server.py` in one shot, then restarts the service.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Dataset root** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts — `curate_refs.py` and `filter_pure_sage.py` — from `orin-nano` back to the control node. Useful for auditing TTS training data quality without SSH-ing into the node manually.

---

## Playbook Validation Pipeline

All playbooks pass through a three-stage gate (`lab-runner/iac_gate.py`) before execution:

1. **yamllint** — enforces a 140-character line-length limit.
2. **ansible-lint** — runs with profile mode (`-p`).
3. **Syntax check** — `ansible-playbook --syntax-check` against the live inventory.

This ensures structural correctness and style consistency before any playbook touches a node.

---

## Design Principles

- **Hardware-agnostic playbooks:** Use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) rather than hardcoded hardware assumptions.
- **Declarative infra profile:** `profile_infra.yaml` declares roles and intended services; `~/homelab-iac/hardware/<node>.yaml` is the sole source of truth for hardware specs.
- **Idempotent deploys:** Services use `creates:` guards on venv creation, systemd `enabled: true` + `state: started`, and handler-based restarts only on actual changes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-08 11:28 PM EST.*
