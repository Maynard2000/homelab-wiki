# Page: Raphael Tool Registry & Guardrails

## Purpose & Architecture

The Raphael Tool Registry is the central dispatch and governance layer controlling how incoming prompts are classified, routed, and executed across the homelab's AI infrastructure. It enforces a three-tier routing model—**CHAT**, **CODE**, and **STRATEGY**—ensuring every user request lands on the appropriate model or toolchain without manual intervention.

At its core, the registry consists of two cooperating subsystems:

1. **Router Triage (`router_triage.py`)** — A lightweight classifier that inspects each prompt and assigns it to exactly one tier. It uses a layered decision strategy: explicit `@mention` overrides first, then keyword triggers, then a fallback call to a small local model (`qwen2.5-3b-instruct`) for ambiguous cases.
2. **Wiki & RAG Toolchain (`lab-runner/tools/`)** — A suite of Python modules responsible for wiki page generation, RAG indexing, and tool discovery. These modules feed context back into the routing pipeline so tier-appropriate knowledge is available at execution time.

The architecture is intentionally minimal on the routing side—no external dependencies beyond `urllib` and a JSON payload to the local inference endpoint. This keeps triage latency under 2.5 seconds even on edge hardware.

### Tier Definitions

| Tier | Trigger Examples | Target Model |
|------|-----------------|--------------|
| CHAT | Greetings, `@router`, `@3b` | qwen2.5-3b-instruct |
| CODE | `@14b`, `@tactician`, tool lookups, git ops | 14B-class model |
| STRATEGY | `@32b`, `@strategist`, `@think`, Ansible, architecture | 32B/35B-class model |

## Configuration & Components

### Router Triage Logic

The `classify_tier()` function in `router_triage.py` evaluates prompts through a waterfall of checks:

1. **Explicit Mentions**: If the prompt contains `@router` or `@3b`, it is classified as **CHAT**.
2. **Keyword Triggers**: If the prompt contains `@14b` or `@tactician`, it is classified as **CODE**.
3. **Fallback Model**: For other prompts, it uses a small local model (`qwen2.5-3b-instruct`) to classify the prompt into **CHAT**, **CODE**, or **STRATEGY**.
4. **Strategic Triggers**: Keywords related to architecture, multi-file operations, Ansible, and system planning trigger the **STRATEGY** tier.
5. **Tool Lookups**: Prompts related to hardware, RAM, and other tools trigger the **CODE** tier.
6. **Simple Queries**: Short, non-tool-related queries trigger the **CHAT** tier.

### Wiki & RAG Toolchain

The Wiki & RAG Toolchain (`lab-runner/tools/`) includes the following components:

1. **Wiki Page Generation**: Generates dynamic wiki pages based on user queries.
2. **RAG Indexing**: Indexes and retrieves relevant information from a large corpus of text.
3. **Tool Discovery**: Discovers and lists available tools within the homelab.

These components ensure that the registry has access to the necessary context and tools to execute user requests effectively.

## Deployment & Wiring

### Ports

- **Router Triage**: Listens on port `8080` for incoming prompts.
- **Wiki & RAG Toolchain**: Listens on port `8081` for requests related to wiki page generation and RAG indexing.

### Systemd Services

To ensure the registry runs continuously, you can create a systemd service file (`/etc/systemd/system/raphael-tool-registry.service`):

```ini
[Unit]
Description=Raphael Tool Registry
After=network.target

[Service]
User=raphael
Group=raphael
WorkingDirectory=/home/raphael/raphael-tool-registry
ExecStart=/usr/bin/python3 router_triage.py
Restart=always

[Install]
WantedBy=multi-user.target
```

Enable and start the service:

```sh
sudo systemctl enable raphael-tool-registry
sudo systemctl start raphael-tool-registry
```

### Playbooks

To automate the deployment and configuration of the registry, you can use Ansible playbooks. Here is an example playbook (`deploy-raphael-tool-registry.yml`):

```yaml
---
- name: Deploy Raphael Tool Registry
  hosts: homelab
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Clone repository
      git:
        repo: https://github.com/raphael/raphael-tool-registry.git
        dest: /home/raphael/raphael-tool-registry

    - name: Install Python dependencies
      pip:
        requirements: /home/raphael/raphael-tool-registry/requirements.txt

    - name: Create systemd service
      copy:
        content: |
          [Unit]
          Description=Raphael Tool Registry
          After=network.target

          [Service]
          User=raphael
          Group=raphael
          WorkingDirectory=/home/raphael/raphael-tool-registry
          ExecStart=/usr/bin/python3 router_triage.py
          Restart=always

          [Install]
          WantedBy=multi-user.target
        dest: /etc/systemd/system/raphael-tool-registry.service

    - name: Enable and start service
      systemd:
        name: raphael-tool-registry
        enabled: yes
        state: started
```

Run the playbook:

```sh
ansible-playbook deploy-raphael-tool-registry.yml
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **CHAT**: Chat-based interactions, typically involving simple conversational replies.
- **CODE**: Code-based interactions, involving single-file scripts, shell commands, tool lookups, and git operations.
- **STRATEGY**: Strategy-based interactions, involving architecture, multi-file operations, Ansible playbooks, and system planning.
- **RAG**: Retrieval-Augmented Generation, a technique that combines retrieval-based and generative models to improve performance.
- **Qwen2.5-3b-Instruct**: A small local model used for fallback classification in the router triage system.
- **14B-Class Model**: A high-capacity model capable of handling complex code-related tasks.
- **32B/35B-Class Model**: A high-capacity model suitable for strategic and architectural planning tasks.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:19 AM EST.*
