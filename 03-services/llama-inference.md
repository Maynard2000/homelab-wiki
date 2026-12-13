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
| LLM_HOST | `127.0.0.1` |
| LLM_PORT | `8080` |
| MODEL | `qwen2.5-coder-14b` |
| ORIN_NANO_MODEL | `/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |
| ORIN_HOST | `192.168.1.128` |
| ORIN_NANO_HOST | `192.168.1.116` |
| ROUTER_URL | `http://192.168.1.116:8085/v1` |
| ORIN_LLM_URL | `http://192.168.1.128:8080/v1` |
| SSH_USER | `ubuntu` |
| SSH_KEY_PATH | `<redacted>` |

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| LLM_HOST | `127.0.0.1` |
| LLM_PORT | `8080` |
| MODEL | `qwen2.5-coder-7b` |
| Z170N_MODEL | `qwen2.5-coder-7b` |
| ORIN_HOST | `192.168.1.128` |
| ORIN_NANO_HOST | `192.168.1.116` |
| ROUTER_URL | `http://192.168.1.116:8085/v1` |
| ORIN_LLM_URL | `http://192.168.1.128:8080/v1` |
| SSH_USER | `ubuntu` |
| SSH_KEY_PATH | `<redacted>` |

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| LLM_HOST | `127.0.0.1` |
| LLM_PORT | `8080` |
| MODEL | `qwen4-35b-a3b-ud-iq4_xs` |
| ORIN_MODEL | `/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |
| ORIN_HOST | `192.168.1.128` |
| ORIN_NANO_HOST | `192.168.1.116` |
| ROUTER_URL | `http://192.168.1.116:8085/v1` |
| ORIN_LLM_URL | `http://192.168.1.128:8080/v1` |
| SSH_USER | `ubuntu` |
| SSH_KEY_PATH | `<redacted>` |

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **orin-nano (Tier-0)**: 8080 (llama-server), 8085 (router_triage.py)
- **maynard-Z170N-Gaming-5 (Tier-1)**: 8080 (llama-server)
- **agx-orin (Tier-2)**: 8080 (llama-server)

### Systemd Services

#### Tier-0: Router / Triage (`orin-nano`)

```ini
[Unit]
Description=Router and Triage Service
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/bin/python3 /path/to/router_triage.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

```ini
[Unit]
Description=Fast Tactician Service
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/bin/python3 /path/to/llama-server --model qwen2.5-coder-7b
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Tier-2: Deep Strategist (`agx-orin`)

```ini
[Unit]
Description=Deep Strategist Service
After=network.target

[Service]
User=ubuntu
ExecStart=/usr/bin/python3 /path/to/llama-server --model qwen4-35b-a3b-ud-iq4_xs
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
        src: config.py.j2
        dest: /path/to/config.py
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

    - name:

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:49 PM EST.*
