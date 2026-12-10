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
- Installs a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always` and a 3-second restart delay.
- Enables and starts the service immediately.

**Data flow:** HTTP requests hit port `8003` → Uvicorn → FastAPI app (`main:app`) → tree-sitter parsers analyze source code ASTs and BeautifulSoup parses web contracts.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Service name** | Piper TTS server |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime |

**What it does:** Deploys a custom text-to-speech synthesis server on the Pi 4 worker. The playbook uses a `raw` module (no Python dependency on target) to:

- Set the system clock to a fixed date for reproducible builds.
- Write a self-contained `server.py` that loads the Piper ONNX model via `onnxruntime` (CPU provider).
- Convert input text to phoneme IDs using `espeak-ng` with IPA output.
- Apply custom DSP post-processing: +4% pitch lift for a youthful/crystalline tone, plus an 11ms harmonic shimmer effect (18% wet mix) for character.
- Serve synthesized WAV audio over HTTP with a `/health` endpoint.

**Synthesis pipeline:** Text → `espeak-ng` (IPA phonemes) → phoneme ID mapping → ONNX inference (noise_scale=0.25, length_scale=0.88, noise_w=0.30) → DSP post-processing → WAV output.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node using `ansible.builtin.fetch`. Used to audit and iterate on TTS training data quality without SSH-ing into the target interactively.

---

## Deployment Patterns & Wiring

- **Privilege escalation:** `deploy_mapper.yml` uses `become: true` at the play level. `deploy_tts.yml` uses inline privilege escalation via `doas` or `sudo` within a `raw` command.
- **Systemd integration:** Services are registered as systemd units under `/etc/systemd/system/`, enabled at boot, and managed with `daemon_reload` + restart handlers.
- **Inventory precedence:** Where `ARCHITECTURE.md` and `inventory.json` conflict, `inventory.json` wins (per `INF-001`).
- **Node alias:** `jetson-orin` and `agx-orin` refer to the same node (per `INF-002`).
- **Verification:** Worker node deployments are verified with `--check --diff` before any apply (per `DIR-007`).

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 12:01 AM EST.*
