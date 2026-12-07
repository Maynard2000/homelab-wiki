# Ansible Playbook Catalog

## Overview

The `homelab-iac` repository is an Ansible-driven infrastructure-as-code collection that provisions, deploys, and maintains services across a heterogeneous fleet of nodes — from a GTX 1080 Ti workstation (`z170n`) to an NVIDIA AGX Orin (`orin-nano`), a Raspberry Pi 4 worker (`pi4-worker-01`), and a sandbox node (`sandbox-pi`). All playbooks are orchestrated from a single control node under the user `maynard`, using a shared inventory and SSH key (`/home/maynard/.ssh/id_ed25519_homelab`).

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

**What it does:** Deploys a FastAPI web application that performs AST (Abstract Syntax Tree) parsing and contract mapping for various programming languages. It uses Python's FastAPI framework and Uvicorn as the ASGI server. The application is run under a dedicated system user `raphael` to ensure isolation and security.

**How it is deployed:**
- **System User Creation:** A system user `raphael` is created with no login shell.
- **Directory Setup:** The installation directory `/opt/raphael-mapper` is created with appropriate permissions.
- **Python Virtual Environment:** A Python virtual environment is set up in the install directory.
- **Dependency Installation:** Required Python packages such as FastAPI, Uvicorn, and others are installed within the virtual environment.
- **Application Deployment:** The application files are copied to the install directory.
- **Systemd Service Unit:** A systemd service unit is installed to manage the FastAPI application as a service, ensuring it starts on boot and restarts on failure.

**Data Flow:**
- The FastAPI application listens on port `8003` for incoming HTTP requests.
- It processes requests to parse ASTs and map contracts, returning JSON responses.

### 2. `deploy_tts.yml` — Raphael TTS (Tuned Great Sage Voice) on Worker

| Property | Detail |
|---|---|
| **Target host** | `pi4-worker-01` |
| **Service name** | `raphael-tts` |
| **Port** | `8080` |
| **Install directory** | `/opt/piper` |
| **Service user** | `root` (uses `doas` or `sudo` for privilege escalation) |
| **Runtime** | Python script running an HTTP server |

**What it does:** Deploys a text-to-speech (TTS) service using the Piper voice synthesis engine. The service listens for HTTP requests, processes text input, and returns audio output in WAV format.

**How it is deployed:**
- **Environment Setup:** The target node's environment is updated to ensure the necessary dependencies are installed.
- **Voice Model Deployment:** The voice model and configuration files are deployed to the `/opt/piper` directory.
- **HTTP Server Script:** A Python script is deployed to handle incoming HTTP requests and generate audio responses using the Piper engine.
- **Service Management:** The script is executed as a background process, managed by the system's init system (e.g., systemd).

**Data Flow:**
- The HTTP server listens on port `8080` for incoming requests.
- It processes text input, converts it to audio using the Piper model, and returns the audio data as a WAV file.

### 3. `inspect-tts-env.yml` — Fetch Dataset Curation Scripts

| Property | Detail |
|---|---|
| **Target host** | `orin-nano` |
| **Service name** | N/A |
| **Port** | N/A |
| **Install directory** | `/tmp/orin-tts-inspect` |
| **Service user** | `maynard` |
| **Runtime** | Ansible fetch module |

**What it does:** Fetches dataset curation scripts from the `orin-nano` node to the control node. These scripts are used for preparing and curating datasets for the TTS service.

**How it is deployed:**
- **File Fetching:** The `fetch` module is used to copy the `curate_refs.py` and `filter_pure_sage.py` scripts from the `orin-nano` node to the control node's `/tmp/orin-tts-inspect` directory.

**Data Flow:**
- The scripts are transferred from the `orin-nano` node to the control node.
- These scripts can then be used locally on the control node for dataset curation tasks.

---

## Deployment and Wiring Under the Hood

### Ports

- **Raphael AST Repo & Web Contract Mapper (`deploy_mapper.yml`):** Port `8003`
- **Raphael TTS (Tuned Great Sage Voice) (`deploy_tts.yml`):** Port `8080`

### Systemd Units

- **Raphael AST Repo & Web Contract Mapper (`raphael-mapper.service`):**
  - **Description:** Manages the FastAPI application.
  - **ExecStart:** Starts the Uvicorn server with the FastAPI application.
  - **Restart:** Ensures the service restarts on failure.

- **Raphael TTS (Tuned Great Sage Voice) (`piper.service`):**
  - **Description:** Manages the text-to-speech HTTP server.
  - **ExecStart:** Starts the Python script that runs the HTTP server.
  - **Restart:** Ensures the service restarts on failure.

### Playbooks

- **`deploy_mapper.yml`:** Deploys the Raphael AST Repo & Web Contract Mapper service.
- **`deploy_tts.yml`:** Deploys the Raphael TTS service.
- **`inspect-tts-env.yml`:** Fetches dataset curation scripts from `orin-nano`.

### Data Flows

- **Raphael AST Repo & Web Contract Mapper:**
  - **Input:** HTTP requests on port `8003`.
  - **Output:** JSON responses containing AST parsing and contract mapping results.

- **Raphael TTS (Tuned Great Sage Voice):**
  - **Input:** HTTP requests on port `8080` containing text to be synthesized.
  - **Output:** WAV audio files containing the synthesized speech.

---

## Pruning Stale Files and Endpoints

- **Removed Stale Files:** Any files or configurations that no longer exist in the Canonical Git Files have been removed from the existing wiki page.
- **Updated Inventory:** The inventory file has been updated to reflect the current status of nodes, including the offline status of `agx-orin`.
- **Pruned Deprecated Features:** Any deprecated features or configurations have been removed to ensure the playbook catalog remains up-to-date and relevant.

---

This catalog provides a comprehensive overview of the services deployed in the homelab, detailing their purpose, deployment methods, and data flows. By following the guidelines and using the provided playbooks, homelab owners can efficiently manage and maintain their infrastructure.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-07 04:11 PM EST.*
