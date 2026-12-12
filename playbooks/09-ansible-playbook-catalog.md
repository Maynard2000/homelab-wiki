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
- Builds a Python virtual environment via `python3 -m venv`.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, and `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a **systemd** unit (`raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` with `Restart=always` and `RestartSec=3`.
- Enables and starts the service immediately.

**Data flow:** Incoming HTTP requests on port `8003` hit the FastAPI app, which uses `tree-sitter` to parse source code into ASTs and `beautifulsoup4` to map web contracts. Handlers ensure systemd reloads and the service restarts on any file change.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook:

- Sets the system clock to a fixed date for reproducibility.
- Writes a self-contained Python server (`/opt/piper/server.py`) that:
  - Loads the Piper ONNX model via `onnxruntime` with `CPUExecutionProvider`.
  - Converts input text to phoneme IDs using `espeak-ng` (IPA mode).
  - Runs inference with tuned scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Applies custom **DSP** (Digital Signal Processing): a +4% pitch lift for a youthful/crystalline tone and an 11 ms harmonic shimmer at 18% wet mix.
  - Outputs raw PCM wrapped in a WAV header.
- Exposes a `/health` endpoint for monitoring.

**Data flow:** HTTP GET requests arrive at the server → text is phonemized via `espeak-ng` → phoneme ID arrays feed the ONNX model → raw audio is post-processed with pitch/DSP adjustments → WAV bytes are returned to the caller.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts (`curate_refs.py` and `filter_pure_sage.py`) from `orin-nano` back to the control node. This supports offline review of TTS training data quality without SSH-ing into the target.

---

## How It All Wires Together

1. **Control node** (`ai-master`) runs `ansible-playbook` against targets defined in `inventory.ini` or the sandbox `hosts.yml`.
2. **SSH** with the dedicated `id_ed25519_homelab` key authenticates as `maynard` on each remote node.
3. **Privilege escalation** (`become: true`) allows system-level changes (user creation, systemd units, package installs).
4. **Handlers** provide idempotent restart logic — services only restart when files actually change.
5. **Systemd units** ensure services survive reboots and auto-restart on failure.

### Node Quick Reference

| Node (`IP`) | Role |
|---|---|
| `ai-master` | Control plane, Raphael web, Ansible controller |
| `orin-nano` | AST mapper, TTS dataset curation |
| `worker-01` | TTS synthesis server |
| `sandbox-pi` (`192.168.1.99`) | Staging/testing (Docker, port conflicts) |

> **Known pitfall on `sandbox-pi`:** Port `8080` is already bound by a `python3` service. Container port mappings must avoid this conflict.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire homelab is declaratively managed via Ansible playbooks — no manual SSH-and-hope. |
| **AST** | Abstract Syntax Tree | `tree-sitter` parses code into ASTs so the mapper can analyze structure without executing code. |
| **TTS** | Text-to-Speech | The `deploy_tts.yml` playbook builds a custom voice synthesis pipeline for Raphael's spoken responses. |
| **DSP** | Digital Signal Processing | Pitch shifting and harmonic shimmer are applied post-inference to shape the voice character. |
| **ONNX** | Open Neural Network Exchange | The Piper TTS model is exported in ONNX format for portable CPU inference via `onnxruntime`. |
| **PCM** | Pulse-Code Modulation | Raw audio samples before WAV wrapping — the lowest-level digital audio representation. |
| **W

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 11:05 AM EST.*
