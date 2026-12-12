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
- Builds a Python virtual environment inside the install directory.
- Installs dependencies: `fastapi`, `uvicorn[standard]`, `python-multipart`, `beautifulsoup4`, `tree-sitter`, `tree-sitter-javascript`, and `tinycss2`.
- Copies application files from `files/raphael-mapper/` into the install directory.
- Writes a systemd unit (`raphael-mapper.service`) that runs `uvicorn main:app --host 0.0.0.0 --port 8003` with `Restart=always` and a 3-second restart delay.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` (daemon-reload) and `Restart raphael-mapper` are triggered by file changes or unit updates.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |

**What it does:** Deploys a custom **TTS** (Text-to-Speech) synthesis server on `worker-01`. The playbook uses a `raw` module with privilege escalation (`doas` or `sudo`) to:

- Set the system clock to a fixed timestamp.
- Write a self-contained `server.py` that loads a Piper ONNX model via `onnxruntime`.
- Convert input text to phoneme IDs using `espeak-ng` (IPA mode), then run inference through the ONNX session.
- Apply custom DSP post-processing: a +4% pitch lift for a youthful/crystalline tone, plus an 11 ms harmonic shimmer effect (18% wet mix) for a signature "Voice of the World" character.
- Tune synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp delivery), `noise_w=0.30` (even cadence).
- Output raw PCM wrapped in a WAV header, served over HTTP with a `/health` endpoint.

**Key detail:** This playbook uses `gather_facts: false` and the `raw` module rather than standard Ansible modules, making it a low-level deployment that bypasses Python dependency on the target.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Dataset root** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull two dataset curation scripts from `orin-nano` back to the control node:

- `curate_refs.py` — reference audio curation logic.
- `filter_pure_sage.py` — filtering logic for "pure sage" voice samples.

This is a read-only diagnostic playbook used to review and iterate on TTS training data quality without SSH-ing into the target interactively.

---

## How It All Wires Together

1. **Control node** (`ai-master`) holds the `homelab-iac` repo and `ansible.cfg` pointing to `inventory.ini`.
2. **SSH connectivity** uses the `id_ed25519_homelab` key; host key checking is disabled for convenience in a trusted LAN.
3. **Playbooks target specific hosts** by inventory group name (`orin-nano`, `worker-01`, `sandbox`).
4. **Privilege escalation** varies: `deploy_mapper.yml` uses `become: true` (sudo), while `deploy_tts.yml` uses `raw` with inline `doas`/`sudo` detection.
5. **Systemd integration** ensures services survive reboots — `deploy_mapper.yml` explicitly enables the unit; `deploy_tts.yml` manages the process inline.
6. **Data flow:** The mapper on `orin-nano:8003` serves AST analysis; the TTS on `worker-01` serves voice synthesis; dataset scripts flow from `orin-nano` back to the control node for review.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo is IaC — servers are configured declaratively via version-controlled playbooks rather than manual SSH sessions. |
| **AST** | Abstract Syntax Tree | A tree representation of source code structure. The mapper uses `tree-sitter` to parse JS/CSS into ASTs for code analysis and web contract mapping. |
| **TTS** | Text-to-Speech | Converts text to spoken audio. The `deploy_tts.yml` playbook deploys a custom Piper-based TTS engine with DSP tuning for Raphael's voice character. |
| **DSP** | Digital Signal Processing | Post-processing applied to raw TTS audio (pitch shifting, echo/shimmer) to shape the final voice output. |
| **SSH** | Secure Shell | The encrypted protocol Ansible uses to connect to remote nodes and execute playbooks. |
| **YAML** | YAML Ain't Markup Language | The configuration language used for Ansible inventories, playbooks, and variable files. |
| **ONNX** | Open Neural Network Exchange | An open format for machine learning models. The TTS server loads a Piper model in ONNX format for CPU-efficient inference.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 06:36 PM EST.*
