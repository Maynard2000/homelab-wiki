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
- Copies application files from `files/raphael-mapper/` to the install directory.
- Installs a systemd unit (`raphael-mapper.service`) that runs Uvicorn on `0.0.0.0:8003` with `Restart=always`.
- Enables and starts the service immediately.

**Handlers:** `Reload systemd` and `Restart raphael-mapper` are triggered on file or unit changes.

---

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice)

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Install directory** | `/opt/piper` |
| **Model** | `en_US-amy-medium.onnx` (Piper) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech synthesis server on the Pi 4 worker. The playbook writes a self-contained Python server (`/opt/piper/server.py`) that:

- Loads the `en_US-amy-medium` ONNX model via `onnxruntime` (CPU provider).
- Converts input text to phoneme IDs using `espeak-ng` IPA output.
- Applies custom DSP tuning: +4% pitch lift, 11 ms harmonic shimmer at 18% wet mix.
- Uses tuned synthesis scales: `noise_scale=0.25` (deadpan), `length_scale=0.88` (crisp), `noise_w=0.30` (even cadence).
- Outputs 16-bit mono WAV via a `/health` endpoint and synthesis route.

**Deployment method:** Uses `raw` module (no Python dependency on target) with a heredoc to write the server file, then restarts the service.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Fetch

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Source directory** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that pulls dataset curation scripts (`curate_refs.py`, `filter_pure_sage.py`) from `orin-nano` back to the control node using `ansible.builtin.fetch`. Used for auditing or iterating on TTS training data pipelines without SSH-ing into the node.

---

## Service Bring-Up SOP

Per the runbook (`wiki.home/runbooks/service-bringup-sop.md`), new services follow this sequence:

1. **Select target node** — choose from `orin`, `appliance`, `pi4-worker-01`.
2. **Prepare directory** — create `/opt/<service>` on the node.
3. **Deploy via Ansible** — run `~/homelab-iac/playbooks/<service>.yml`.
4. **Start & enable** — ensure systemd (or OpenRC) unit is active.
5. **Verify** — health check, review logs, rollback if needed.
6. **Post-deploy hygiene** — commit to `homelab-iac`, update wiki.

---

## Known Pitfalls & Lessons

- **Port `8080` on `sandbox-pi` (`192.168.1.99`):** An existing `python3` service already binds `0.0.0.0:8080`. Container port mappings to `8080` will fail with `address already in use`.
- **Inventory syntax:** Always use standard YAML `all → children` structure with SSH. Avoid `ansible_connection: local` at play level unless intentionally targeting the control node.
- **Pre-flight check:** Always ping the target before running staging playbooks to confirm SSH connectivity.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 02:04 AM EST.*
