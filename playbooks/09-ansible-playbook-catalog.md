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
- Writes a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always` and a 3-second restart delay.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` fire on file or unit changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `worker-01` |
| **Service path** | `/opt/piper/server.py` |
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime (CPU) |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech server on `worker-01` using the Piper ONNX voice model. The playbook:

- Sets the system clock to a fixed timestamp (`2026-12-03 01:57:24 UTC`) for reproducibility.
- Writes a self-contained Python HTTP server (`/opt/piper/server.py`) that:
  - Accepts text via HTTP GET, converts it to IPA phonemes using `espeak-ng`, then runs inference through ONNX Runtime.
  - Applies custom DSP: a +4% pitch lift for a crystalline tone and an 11ms harmonic shimmer effect (18% wet mix).
  - Uses tuned synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
  - Returns raw PCM WAV audio.
- Exposes a `/health` endpoint for liveness checks.

**Data flow:** Text → `espeak-ng` IPA → phoneme ID mapping → ONNX inference → DSP post-processing → WAV bytes → HTTP response.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` (control node) |

**What it does:** A lightweight inspection playbook that pulls two dataset curation scripts (`curate_refs.py` and `filter_pure_sage.py`) from `orin-nano` back to the control node for review. Uses `ansible.builtin.fetch` with `flat: true` to copy files without preserving directory structure. This is a read-only diagnostic playbook—no changes are made on the target.

---

## Recent Changes & Tooling

Recent commits have focused on operational hardening:

- **`reset_sandbox` tool** — Added a verified tool for immutable overlayroot resets, wired into the mutating-tools confirmation gate. It passes `homelab-iac/inventory.ini` and verifies boot timestamp changes post-reset.
- **Hang-watchdog** — A 180-second background watchdog is now wired into task heartbeats and the ticket engine, catching stalled Ansible runs.
- **`create_tool` hardening** — Fence/think stripping and syntax retry logic improved for tool creation.
- **Node rename** — `pi4-worker-01` renamed to `worker-01` across telemetry metadata, triage, and inventory.

---

## Deployment SOP

Per the service bring-up runbook (`service-bringup-sop.md`), all worker node deployments happen exclusively through Ansible playbooks in `homelab-iac`, verified with `--check --diff` before any apply. Where `ARCHITECTURE.md` and `inventory.json` conflict, **`inventory.json` wins**. The alias `jetson-orin` is equivalent to `agx-orin`.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-10 08:01 PM EST.*
