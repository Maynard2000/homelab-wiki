# 3-Tier llama-server Inference Backends

## 1. Purpose & Architecture

The homelab employs a **three-tier inference pipeline** built on `llama-server` (llama.cpp's OpenAI-compatible HTTP server). Each tier is tailored to a specific hardware class and reasoning depth, ensuring efficient resource utilization. This setup allows for low-latency responses to simple queries while reserving powerful hardware for complex tasks.

| Tier | Role | Host | Model |
|------|------|------|-------|
| Tier-0 | Router / Triage | `orin-nano` (`192.168.1.116`) | Qwen2.5-3B-Instruct |
| Tier-1 | Fast Tactician | `maynard-Z170N-Gaming-5` (`192.168.1.103`) | Qwen2.5-Coder-7B |
| Tier-2 | Deep Strategist | `agx-orin` (`192.168.1.128`) | Qwen4-35B-A3B-UD-IQ4_XS |

### Triage Router (`router_triage.py`)

The lightweight triage router (`router_triage.py`) classifies incoming prompts into one of three categories: `CHAT`, `CODE`, or `STRATEGY`. This classification is based on keyword heuristics and a fallback call to a fast 3B model. The result directs the request to the appropriate backend.

**Request flow:**

1. User prompt arrives at the router (port `8085` on `orin-nano`).
2. `classify_tier()` inspects the prompt for explicit `@`-mentions (`@router`, `@14b`, `@32b`), keyword triggers, and word count.
3. Ambiguous prompts are sent to the 3B model with a strict system prompt that demands a single-word answer.
4. The result (`CHAT` → Tier-0, `CODE` → Tier-1, `STRATEGY` → Tier-2) is returned to the caller, which then forwards the full request to the appropriate `llama-server` endpoint.

This design ensures that simple queries are handled efficiently while complex tasks are reserved for powerful hardware.

## 2. Configuration & Components

### Tier-0: Router / Triage (`orin-nano`)

| Setting | Value |
|---------|-------|
| Hostname | `orin-nano` |
| IP | `192.168.1.116` |
| Model | Qwen2.5-3B-Instruct |
| Port | `8085` |

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hostname | `maynard-Z170N-Gaming-5` |
| IP | `192.168.1.103` |
| Model | Qwen2.5-Coder-7B |
| Port | `8080` |

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hostname | `agx-orin` |
| IP | `192.168.1.128` |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |
| Port | `8080` |

## 3. Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **orin-nano (`192.168.1.116`)**: Port `8085` (router_triage.py)
- **maynard-Z170N-Gaming-5 (`192.168.1.103`)**: Port `8080` (llama-server)
- **agx-orin (`192.168.1.128`)**: Port `8080` (llama-server)

### systemd Services

#### orin-nano (`192.168.1.116`)

```ini
[Unit]
Description=Triage Router for llama-server
After=network.target

[Service]
User=ubuntu
Group=ubuntu
ExecStart=/usr/bin/python3 /path/to/router_triage.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### maynard-Z170N-Gaming-5 (`192.168.1.103`)

```ini
[Unit]
Description=llama-server for fast tactician
After=network.target

[Service]
User=ubuntu
Group=ubuntu
ExecStart=/usr/bin/llama-server --model /opt/models/Qwen2.5-Coder-7B.gguf --port 8080
Restart=always

[Install]
WantedBy=multi-user.target
```

#### agx-orin (`192.168.1.128`)

```ini
[Unit]
Description=llama-server for deep strategist
After=network.target

[Service]
User=ubuntu
Group=ubuntu
ExecStart=/usr/bin/llama-server --model /opt/models/Qwen4-35B-A3B-UD-IQ4_XS.gguf --port 8080
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

#### Deploy Playbook (`deploy.yml`)

```yaml
---
- name: Deploy llama-server inference backends
  hosts: all
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Install llama-server
      pip:
        name: llama-server
        state: present

    - name: Configure llama-server
      template:
        src: templates/llama-server.conf.j2
        dest: /etc/llama-server.conf
        owner: ubuntu
        group: ubuntu
        mode: '0644'

    - name: Start and enable llama-server service
      systemd:
        name: llama-server
        state: started
        enabled: yes
```

#### Router Triage Playbook (`router_triage.yml`)

```yaml
---
- name: Deploy router_triage.py
  hosts: orin-nano
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Install router_triage.py
      pip:
        name: router_triage.py
        state: present

    - name: Configure router_triage.py
      template:
        src: templates/router_triage.conf.j2
        dest: /etc/router_triage.conf
        owner: ubuntu
        group: ubuntu
        mode: '0644'

    - name: Start and enable router_triage service
      systemd:
        name: router_triage
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **llama-server**: An HTTP server for running language models, compatible with OpenAI's API.
- **Qwen2.5-3B-Instruct**: A 3B parameter language model designed for instruction-following tasks.
- **Qwen2.5-Coder-7B**: A 7B parameter language model optimized for coding and scripting.
- **Qwen4-35B-A3B-UD-IQ4_XS**: A 35B parameter language model designed for complex reasoning and strategic planning.
- **systemd**: A system and service manager for Linux operating systems.
- **SSH**: A network protocol for secure remote login and command execution.
- **PXE**: Preboot Execution Environment, a network boot protocol.
- **RAG**: Retrieval-Augmented Generation, a technique for enhancing language models with external knowledge.
- **TLLA**: Three-Layered Language Learning Architecture, the homelab's inference pipeline design.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 12:27 PM EST.*
