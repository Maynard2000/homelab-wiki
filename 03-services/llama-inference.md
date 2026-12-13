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
| Environment Variables | `LLM_HOST=127.0.0.1`, `LLM_PORT=8080`, `API_URL=http://127.0.0.1:8080/v1`, `MODEL=qwen2.5-coder-14b`, `ORIN_NANO_MODEL=/opt/models/Qwen2.5-3B-Instruct-Q4_K_M.gguf` |

### Tier-1: Fast Tactician (`maynard-Z170N-Gaming-5`)

| Setting | Value |
|---------|-------|
| Hostname | `maynard-Z170N-Gaming-5` |
| IP | `192.168.1.103` |
| Model | Qwen2.5-Coder-7B |
| Port | `8080` |
| Environment Variables | `LLM_HOST=127.0.0.1`, `LLM_PORT=8080`, `API_URL=http://127.0.0.1:8080/v1`, `MODEL=qwen2.5-coder-7B`, `Z170N_MODEL=qwen2.5-coder-7b` |

### Tier-2: Deep Strategist (`agx-orin`)

| Setting | Value |
|---------|-------|
| Hostname | `agx-orin` |
| IP | `192.168.1.128` |
| Model | Qwen4-35B-A3B-UD-IQ4_XS |
| Port | `8080` |
| Environment Variables | `LLM_HOST=127.0.0.1`, `LLM_PORT=8080`, `API_URL=http://127.0.0.1:8080/v1`, `MODEL=qwen4-35b-a3b-ud-iq4_xs`, `ORIN_MODEL=/opt/models/UD-IQ4_XS/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf` |

## 3. Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Tier-0 (`orin-nano`)**: Port `8085` for triage router.
- **Tier-1 (`maynard-Z170N-Gaming-5`)**: Port `8080` for llama-server.
- **Tier-2 (`agx-orin`)**: Port `8080` for llama-server.

### Systemd Services

- **Tier-0 (`orin-nano`)**:
  ```ini
  [Unit]
  Description=Triage Router
  After=network.target

  [Service]
  User=ubuntu
  ExecStart=/usr/bin/python3 /path/to/router_triage.py
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **Tier-1 (`maynard-Z170N-Gaming-5`)**:
  ```ini
  [Unit]
  Description=llama-server
  After=network.target

  [Service]
  User=ubuntu
  ExecStart=/usr/bin/llama-server --model /opt/models/Qwen2.5-Coder-7B.gguf --port 8080
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

- **Tier-2 (`agx-orin`)**:
  ```ini
  [Unit]
  Description=llama-server
  After=network.target

  [Service]
  User=ubuntu
  ExecStart=/usr/bin/llama-server --model /opt/models/Qwen4-35B-A3B-UD-IQ4_XS-00001-of-00002.gguf --port 8080
  Restart=always

  [Install]
  WantedBy=multi-user.target
  ```

### Playbooks

- **Deploy Playbook (`deploy.yml`)**:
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
            - llama-server
          state: present

      - name: Copy configuration files
        copy:
          src: /path/to/config.py
          dest: /etc/llama-server/config.py
          owner: ubuntu
          group: ubuntu
          mode: '0644'

      - name: Start and enable llama-server service
        systemd:
          name: llama-server
          enabled: yes
          state: started
  ```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **llama-server**: An OpenAI-compatible HTTP server for running language models.
- **Qwen**: A family of language models developed by Alibaba Cloud.
- **AGX Orin**: A high-performance AI development platform by NVIDIA.
- **Systemd**: A system and service manager for Linux operating systems.
- **SSH**: Secure Shell, a network protocol for secure remote login and command-line access.
- **PXE**: Preboot Execution Environment, a network boot protocol.
- **RAG**: Retrieval-Augmented Generation, a technique for improving language models by incorporating external knowledge.

This setup ensures that the homelab can efficiently handle a wide range of inference tasks with the appropriate hardware and software resources.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 11:46 AM EST.*
