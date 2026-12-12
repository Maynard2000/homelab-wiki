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
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always` and a 3-second restart delay.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes, ensuring zero-downtime redeploys.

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

- Sets the system clock to a fixed date (for reproducibility).
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Loads the Piper ONNX model via `onnxruntime` with `CPUExecutionProvider`.
  - Converts input text to phoneme IDs using `espeak-ng` in IPA mode.
  - Runs inference with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Applies custom DSP: +4% pitch lift for a youthful/crystalline tone, plus an 11ms harmonic shimmer at 18% wet mix.
  - Outputs raw PCM wrapped in a WAV header via a `ThreadingHTTPServer` with a `/health` endpoint.

This is a **raw-module** playbook (uses `ansible.builtin.raw` instead of standard modules), meaning it does not require Python on the target and executes shell commands directly over SSH.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Dataset root** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect/` |

**What it does:** A lightweight diagnostic playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py` and `filter_pure_sage.py`) from `orin-nano` back to the control node. This enables offline inspection and iteration on TTS training data without SSH-ing into the node.

---

## How It All Wires Together

```
Control Node (ai-master)
  │
  ├── ansible.cfg ──► inventory.ini (default)
  │                   hosts.yml (sandbox)
  │
  ├── deploy_mapper.yml ──SSH──► orin-nano
  │     └── systemd: raphael-mapper.service (:8003)
  │
  ├── deploy_tts.yml ──SSH──► worker-01
  │     └── /opt/piper/server.py (TTS HTTP server)
  │
  └── inspect-tts-env.yml ──SSH──► orin-nano
        └── fetch: curate scripts → /tmp/
```

**Key architectural decisions:**

- **Hardware-agnostic playbooks:** Use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) rather than hardcoded paths.
- **Inventory as truth:** Live addresses and specs resolve dynamically from `inventory.json` and `profile_infra.yaml`. Hardware specs live in `~/homelab-iac/hardware/<node>.yaml` (`hardware_inventory`) as the sole source of truth.
- **Idempotent deploys:** Every playbook uses `creates:` guards, `state: directory`, and systemd `daemon_reload` to ensure safe re-runs.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo is IaC — declarative, version-controlled infrastructure definitions instead of manual server setup. |
| **AST** | Abstract Syntax Tree | A tree representation of code structure. The `raphael-mapper` service parses source files into ASTs using `tree-sitter` for static analysis. |
| **TTS** | Text-to-Speech | Converts text to audible speech. The `deploy_tts.yml` playbook deploys a custom-tuned Piper voice server. |
| **SSH** | Secure Shell | The transport protocol Ansible uses to execute all remote tasks on target nodes. |
| **YAML** | Yet Another Markup Language | The format for Ansible inventories, playbooks, and configuration files. |
| **DSP** | Digital Signal Processing | The pitch-lift and harmonic shimmer applied to TTS audio output for the "Raphael voice" character. |
| **ONNX** | Open Neural Network Exchange | The model format used by Piper TTS; enables cross-platform inference via `onnxruntime`. |
| **PCM** | Pulse Code Modulation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 02:51 PM EST.*
