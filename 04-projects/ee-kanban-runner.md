# Project: EE Kanban & Hardware TDD Runner

## Purpose & Architecture

The **EE Kanban + Agnostic AI Runner** is a self-contained engineering workflow platform designed for hardware development cycles, including EVT (Engineering Validation Test), DVT (Design Validation Test), and PVT (Production Validation Test) phases. It integrates a visual Kanban board with an autonomous AI task runner that enforces a strict three-stage decomposition pipeline:

1. **Architect** — High-level design phase
2. **Gate** — Validation checkpoint before implementation begins
3. **Atomic Dev Decomposition** — Breaks work into isolated, individually testable units

Each decomposed task undergoes **per-function unit tests** and a **behavioral sandbox QA** layer rendered via `<iframe>`, ensuring code correctness before promotion. The system is LLM-agnostic, accepting any OpenAI-compatible endpoint, making it portable across cloud and local inference backends.

### High-Level Architecture

```
┌──────────────────────────────────────────────┐
│  Browser (Kanban UI on :8088)                │
│  - Board view, task cards, sandbox QA        │
└────────────────┬─────────────────────────────┘
                 │ HTTP / REST
┌────────────────▼─────────────────────────────┐
│  Deploy Target (Ansible-managed host)        │
│  - /api/lint  (server-side HTML/JS lint)     │
│  - /api/git/init  (per-project git repos)    │
│  - /api/project/archive  (archiving)         │
│  - LLM endpoint (user-configured)            │
└──────────────────────────────────────────────┘
```

The platform runs as a single deployable unit on any Linux host reachable via Ansible. No external database or message queue is required; state is stored in per-project Git repositories on the host filesystem.

## Configuration & Components

### Inventory Configuration

To configure the deployment, copy `inventory.example.yml` to `inventory.yml` and set the following variables:

- `ansible_host`: The IP address or hostname of the deploy target.
- `ansible_user`: The username for SSH access to the deploy target.
- `kanban_port`: The port on which the Kanban UI will be accessible.
- `workspace_path`: The path to the workspace directory where projects will be stored.

Example `inventory.yml`:

```yaml
all:
  hosts:
    ee-kanban:
      ansible_host: 192.168.1.100
      ansible_user: ubuntu
      kanban_port: 8088
      workspace_path: /home/ubuntu/ee-kanban-workspace
```

### Deployment

To deploy the platform, run the following command:

```bash
ansible-playbook -i inventory.yml deploy.yml
```

### Accessing the Kanban UI

After deployment, open `http://<ansible_host>:8088` in your web browser. Enter your OpenAI-compatible LLM endpoint URL(s) in the top bar to configure the AI task runner.

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **8088**: Kanban UI
- **22**: SSH (for Ansible)

### Systemd Service

The platform is managed by a systemd service. The service file is located at `/etc/systemd/system/ee-kanban.service`. Ensure it is enabled and started:

```bash
sudo systemctl enable ee-kanban
sudo systemctl start ee-kanban
```

### Playbooks

The deployment is handled by an Ansible playbook located at `deploy.yml`. This playbook performs the following tasks:

1. Installs necessary dependencies.
2. Clones the platform repository.
3. Configures the environment.
4. Starts the Kanban UI service.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **LLM**: Large Language Model
- **EVT**: Engineering Validation Test
- **DVT**: Design Validation Test
- **PVT**: Production Validation Test
- **Kanban**: Visual workflow board
- **Ansible**: Automation tool
- **Git**: Version control system
- **HTML/JS**: Hypertext Markup Language and JavaScript
- **REST**: Representational State Transfer
- **LLM-agnostic**: Not dependent on a specific LLM implementation

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:11 AM EST.*
