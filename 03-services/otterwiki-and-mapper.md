# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are integral components of the homelab's infrastructure, designed to enhance documentation and code intelligence. OtterWiki serves as a human-readable documentation hub accessible at `http://wiki.home`, while `raphael-mapper` is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on-the-fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository (`WIKI_REPO`) and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

`raphael-mapper` enables Raphael's **Scout & Surgeon** code-editing pipeline to inspect multi-file projects using ~1.5k–3k tokens instead of reading entire files. It parses Python source via the stdlib `ast` module, producing structured representations of imports, classes, functions, and call graphs. This dramatically reduces context-window consumption during code analysis tasks.

Both services run on `orin-nano` and are managed via Ansible playbooks with systemd units for automatic restart and boot-time activation.

## Configuration & Components

### Service Inventory

| Service | Host (`IP`) | Port | Unit |
|---------|-------------|------|------|
| OtterWiki | `orin-nano` (`192.168.1.116`) | `8080` | `otterwiki.service` |
| Raphael Mapper | `orin-nano` (`192.168.1.116`) | `8003` | `raphael-mapper.service` |

### OtterWiki Components

- **Web Interface:** Serves Markdown pages at `http://wiki.home` on port `8080`
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`) and served via OtterWiki's built-in web server
- **Curate Tool:** `curate_wiki` discovers new subjects, synthesizes content, and publishes pages
- **Write Tool:** `wiki_write` commits changes to the Git repository

### Raphael Mapper Components

- **FastAPI Service:** Listens on port `8003` and provides endpoints for parsing source repositories
- **AST Parsing:** Uses Python's `ast` module to parse Python source code
- **Output Formats:** Produces AST, Web Contract Maps, and Config Key Maps

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **OtterWiki:** Port `8080` for web interface
- **Raphael Mapper:** Port `8003` for FastAPI service

### Systemd Units

#### OtterWiki

```ini
[Unit]
Description=OtterWiki Service
After=network.target

[Service]
User=raphael
Group=raphael
WorkingDirectory=/home/raphael/otterwiki
ExecStart=/usr/bin/python3 /home/raphael/otterwiki/otterwiki.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Raphael Mapper

```ini
[Unit]
Description=Raphael Mapper Service
After=network.target

[Service]
User=raphael
Group=raphael
WorkingDirectory=/home/raphael/raphael-mapper
ExecStart=/usr/bin/python3 /home/raphael/raphael-mapper/app.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Ansible Playbooks

#### OtterWiki Playbook

```yaml
---
- name: Deploy OtterWiki
  hosts: orin-nano
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Clone OtterWiki repository
      git:
        repo: https://github.com/raphael/otterwiki.git
        dest: /home/raphael/otterwiki
        version: main

    - name: Install Python dependencies
      pip:
        requirements: /home/raphael/otterwiki/requirements.txt

    - name: Enable and start OtterWiki service
      systemd:
        name: otterwiki.service
        enabled: yes
        state: started
```

#### Raphael Mapper Playbook

```yaml
---
- name: Deploy Raphael Mapper
  hosts: orin-nano
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
        state: present

    - name: Clone Raphael Mapper repository
      git:
        repo: https://github.com/raphael/raphael-mapper.git
        dest: /home/raphael/raphael-mapper
        version: main

    - name: Install Python dependencies
      pip:
        requirements: /home/raphael/raphael-mapper/requirements.txt

    - name: Enable and start Raphael Mapper service
      systemd:
        name: raphael-mapper.service
        enabled: yes
        state: started
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **OtterWiki:** A human-readable documentation hub.
- **AST:** Abstract Syntax Tree, a tree representation of the syntactic structure of source code.
- **FastAPI:** A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **LLM:** Large Language Model, a type of deep learning model that has been trained on a vast corpus of text to understand and generate human-like text.
- **RAG:** Retrieval-Augmented Generation, a technique that combines the strengths of retrieval-based and generative models.
- **SSH:** Secure Shell, a network protocol that provides secure encrypted communication between two networked devices.
- **Git:** A distributed version control system that tracks changes in source code during software development.
- **Markdown:** A plain-text formatting syntax that is easy to read and write, and can be converted to HTML and other formats.
- **Systemd:** A system and service manager for Linux operating systems.
- **Ansible:** An open-source automation tool that automates application deployment, configuration management, and application orchestration.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 03:47 PM EST.*
