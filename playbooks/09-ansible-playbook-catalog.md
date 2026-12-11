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
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Data flow:** Incoming HTTP requests hit port `8003` → Uvicorn → FastAPI app (`main:app`) → tree-sitter parsers produce ASTs → results returned as JSON.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Service path** | `/opt/piper/server.py` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech HTTP server tuned for a "youthful/crystalline" voice profile. The playbook:

- Writes a self-contained Python server (`/opt/piper/server.py`) that uses `espeak-ng` for IPA phonemization and ONNX Runtime for neural synthesis.
- Applies custom DSP post-processing: +4% pitch lift, 11 ms harmonic shimmer at 18% wet mix.
- Synthesis parameters are tuned for a deadpan, crisp delivery (`noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`).
- Exposes a `/health` endpoint and a synthesis endpoint returning raw WAV bytes.
- Sets the system clock to a fixed date (`2026-12-03 01:57:24 UTC`) as part of the deployment step.

**Data flow:** HTTP request with text → `espeak-ng` converts to IPA → phoneme IDs mapped via model config → ONNX session generates audio tensor → DSP post-processing → WAV bytes returned.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Script Fetcher

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |
| **Files fetched** | `curate_refs.py`, `filter_pure_sage.py` |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts from `orin-nano` back to the control node for review. Uses `ansible.builtin.fetch` with `flat: true` to copy files without preserving directory structure. This is a read-only diagnostic playbook—no changes are made on the target.

---

## Deployment Architecture

All playbooks run from the control node as user `maynard` with `become: true` where root privileges are needed. The deployment pattern follows a consistent structure:

1. **User/permissions setup** — system users created with no-login shells.
2. **Directory provisioning** — install directories owned by the service user.
3. **Runtime environment** — Python venvs isolated per service.
4. **Application deployment** — file copies with handler-triggered restarts.
5. **Service management** — systemd units with `Restart=always` for resilience.

**Key ports in use:**

- `8003` — `raphael-mapper` on `orin-nano`
- TTS server on `worker-01` (port defined in server config)

**Known pitfalls from LESSONS.md:**

- Port `8080` on `sandbox-pi` (`192.168.1.99`) is already occupied by a `python3` service—avoid binding containers to it.
- Always verify SSH connectivity with `ansible -m ping` before running staging playbooks against sandbox nodes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 10:31 PM EST.*
