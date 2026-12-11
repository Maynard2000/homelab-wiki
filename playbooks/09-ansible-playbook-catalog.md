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
- Copies application files from `files/raphael-mapper/` to the install directory.
- Writes a **systemd** unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes, ensuring idempotent redeployment.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python HTTP server (`ThreadingHTTPServer`) |
| **Inference** | ONNX Runtime (CPU) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook writes a self-contained Python server (`/opt/piper/server.py`) that:

- Loads the Piper ONNX model (`en_US-amy-medium.onnx`) via `onnxruntime` with `CPUExecutionProvider`.
- Converts text → IPA phonemes using `espeak-ng`, then maps phonemes to model IDs.
- Applies custom **Raphael DSP** post-processing: a +4% pitch lift for a crystalline tone and an 11 ms harmonic shimmer (18% wet mix) for a distinctive voice character.
- Synthesis scales are tuned for a deadpan, crisp delivery: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.
- Outputs raw PCM wrapped in a WAV header, served over HTTP with a `/health` endpoint.

The playbook uses `raw` with privilege escalation (`doas` or `sudo`) and sets the system clock before deploying.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts from `orin-nano` back to the control node:

- `curate_refs.py` — reference audio curation logic.
- `filter_pure_sage.py` — filtering logic for clean voice samples.

This is a diagnostic/development playbook, not a deployment. It enables offline review of TTS training data pipelines without SSH-ing into the target.

---

## How It All Wires Together

```
Control Node (ai-master)
  │
  ├── ansible.cfg ──► inventory.ini (default)
  │                   hosts.yml (sandbox)
  │
  ├── deploy_mapper.yml ──SSH──► orin-nano
  │     └─ systemd: raphael-mapper.service :8003
  │
  ├── deploy_tts.yml ──SSH──► worker-01
  │     └─ /opt/piper/server.py (HTTP TTS)
  │
  └── inspect-tts-env.yml ──fetch──► orin-nano
        └─ pulls scripts to /tmp/
```

- **Ports & Services:** `raphael-mapper` listens on port `8003` on `orin-nano`. The TTS server on `worker-01` runs as a standalone Python process.
- **Privilege escalation:** `deploy_mapper.yml` uses `become: true` (sudo). `deploy_tts.yml` uses `raw` with `doas`/`sudo` fallback.
- **Idempotency:** The mapper playbook uses `creates:` guards on venv creation and `notify` handlers for restarts. The TTS playbook is intentionally imperative (full file overwrite).
- **Hardware awareness:** Per `SKILLS.md`, playbooks should use `ansible_facts`, filesystem `UUID=` labels, and capability checks (`command -v nvidia-smi`) rather than hardcoding hardware paths.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo treats server configs as version-controlled code, enabling reproducible deployments. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a tool that parses code into ASTs using `tree-sitter`, enabling structural analysis of repositories. |
| **TTS** | Text-to-Speech | `deploy_tts.yml` deploys a custom voice synthesis server with DSP post-processing for Raphael's voice output. |
| **SSH** | Secure Shell | All Ansible playbooks connect to remote nodes via SSH using the `id_ed25519_homelab` key. |
| **DSP** | Digital Signal Processing | The TTS server applies pitch shifting and harmonic shimmer — classic DSP techniques — to shape the voice character. |
| **PCM** | Pulse-Code Modulation | Raw audio format the TTS server outputs before wrapping in a WAV container. |
| **WAV** | Waveform Audio File Format | The container format the TTS server

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:48 AM EST.*
