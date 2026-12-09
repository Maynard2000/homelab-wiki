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
| **Model** | `en_US-amy-medium.onnx` (Piper TTS) |
| **Runtime** | Python `ThreadingHTTPServer` + ONNX Runtime |
| **Privilege escalation** | `doas` or `sudo` (auto-detected) |

**What it does:** Deploys a custom text-to-speech synthesis server tuned for the "Raphael" voice character. The playbook:

- Writes a self-contained `server.py` to `/opt/piper/` that uses `espeak-ng` for IPA phonemization and ONNX Runtime for neural inference.
- Applies custom DSP post-processing: +4% pitch lift for a crystalline tone, plus an 11 ms harmonic shimmer effect (18% wet mix).
- Synthesis scales are tuned for a deadpan, crisp delivery: `noise_scale=0.25`, `length_scale=0.88`, `noise_w=0.30`.
- Exposes a `/health` endpoint and a synthesis endpoint via `ThreadingHTTPServer`.
- Uses `gather_facts: false` and a `raw` module to avoid Python dependency bootstrapping on the Pi.

---

### 3. `inspect-tts-env.yml` — TTS Dataset Curation Inspector

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Dataset root** | `/opt/raphael-tts-dataset` |
| **Fetch destination** | `/tmp/orin-tts-inspect` |

**What it does:** A lightweight inspection playbook that fetches two dataset curation scripts (`curate_refs.py` and `filter_pure_sage.py`) from `orin-nano` to the control node for local review. Uses `ansible.builtin.fetch` with `flat: true` to pull files without directory structure.

---

### 4. `deploy-orin-llm.yml` — LLM Server on Orin

**What it does:** Compiles and deploys `llama-server` on the Orin node. The playbook includes a CMake build step (`cmake --build`) to compile the LLM inference server from source.

---

## Service Bring-Up SOP

Per the standard operating procedure documented in `wiki.home/runbooks/service-bringup-sop.md`:

1. **Select target node** (e.g., `orin`, `appliance`, `pi4-worker-01`).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy** via Ansible playbook (`~/homelab-iac/playbooks/<service>.yml`).
4. **Start and enable** the service using systemd or OpenRC.
5. **Verify** with health checks and log review.
6. **Post-deploy:** Git commit changes and update the wiki.

---

## Known Pitfalls & Lessons

- **Sandbox inventory syntax:** Play-level list syntax with `ansible_connection: local` causes local execution instead of SSH. Always use the standard `all → children` YAML structure.
- **Port 8080 conflict on `sandbox-pi` (`192.168.1.99`):** An existing `python3` service binds `0.0.0.0:8080`, blocking container port mappings. Choose an alternative host port.
- **Pre-flight ping:** Always run `ansible -i <inventory> <group> -m ping` before executing new staging playbooks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-09 11:21 AM EST.*
