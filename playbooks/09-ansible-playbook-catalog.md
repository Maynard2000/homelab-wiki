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
- Installs a **systemd** unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always` and a 3-second restart delay.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered by file changes, ensuring zero-downtime redeploys.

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
- Converts input text to phoneme IDs using `espeak-ng` in IPA mode.
- Applies custom **DSP** (Digital Signal Processing): a +4% pitch lift for a crystalline tone, plus an 11 ms harmonic shimmer at 18% wet mix.
- Uses tuned inference scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs raw PCM wrapped in a WAV header, served over HTTP with a `/health` endpoint.

**Deployment method:** Uses `raw` module with privilege escalation (`doas` or `sudo`) and a hardcoded UTC timestamp for idempotent redeployment.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that uses `ansible.builtin.fetch` to pull dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node. This supports offline review of TTS training data quality without SSH-ing into the target.

---

## Node & Role Summary

| Node (`IP`) | Primary Role |
|---|---|
| `ai-master` | Control plane — Raphael web, Ansible control node |
| `orin-nano` | AST mapper, TTS dataset curation |
| `worker-01` | TTS inference server |
| `sandbox-pi` (`192.168.1.99`) | Staging/testing (Docker, Nginx experiments) |

---

## Known Pitfalls & Lessons

- **Sandbox inventory syntax:** Play-level list syntax with `ansible_connection: local` causes execution on `ai-master` instead of SSH-ing to `sandbox-pi` (`192.168.1.99`). Always use standard YAML `all → children` structure.
- **Reserved port `8080`:** `sandbox-pi` has a `python3` service already bound to `0.0.0.0:8080`. Container port mappings to `8080` will fail with `address already in use`.
- **Hardware truth:** Keep `profile_infra.yaml` declarative for roles; treat `~/homelab-iac/hardware/<node>.yaml` as the sole source of truth for hardware specs. Write hardware-agnostic playbooks using `ansible_facts` and capability checks.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **IaC** | Infrastructure as Code | The entire `homelab-iac` repo is declarative IaC — no manual SSH config drift. |
| **AST** | Abstract Syntax Tree | `deploy_mapper.yml` deploys a tool that parses code into ASTs for structural analysis. |
| **TTS** | Text-to-Speech | `deploy_tts.yml` provisions the voice synthesis server used by Raphael's voice output. |
| **DSP** | Digital Signal Processing | The TTS server applies custom pitch and shimmer effects via NumPy array operations. |
| **SSH** | Secure Shell | All Ansible playbooks connect to targets over SSH using a dedicated Ed25519 key. |
| **YAML** | YAML Ain't Markup Language | The configuration and inventory format used throughout Ansible and systemd units. |
| **PCM** | Pulse-Code Modulation | Raw audio format the TTS server outputs before WAV wrapping. |
| **WAV** | Waveform Audio File Format | Container format the TTS server produces for HTTP responses. |
| **ONNX** | Open Neural Network Exchange | The model format used by Piper TTS for portable CPU inference. |
| **IPA** | International Phonetic Alphabet | `espeak-ng` outputs IPA phonemes that map to

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:56 PM EST.*
