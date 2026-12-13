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

- **FastAPI Service:** Listens on port `8003` and provides API endpoints for parsing source repositories
- **AST Parser:** Uses Python's `ast` module to parse source code into structured representations
- **Web Contract Maps:** Generates maps of web contracts from source code
- **Config Key Maps:** Generates maps of configuration keys from source code

## Deployment/Wiring

### Ports

- **OtterWiki:** Port `8080` for web interface
- **Raphael Mapper:** Port `8003` for API endpoints

### Systemd Units

#### OtterWiki

```ini
[Unit]
Description=OtterWiki Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/otterwiki serve --port 8080 --repo /path/to/WIKI_REPO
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
ExecStart=/usr/bin/uvicorn raphael_mapper.main:app --host 0.0.0.0 --port 8003
Restart=always

[Install]
WantedBy=multi-user.target
```

### Ansible Playbooks

#### Deploy OtterWiki

```yaml
---
- name: Deploy OtterWiki
  hosts: orin-nano
  become: yes
  tasks:
    - name: Install OtterWiki
      apt:
        name: otterwiki
        state: present

    - name: Configure OtterWiki
      template:
        src: otterwiki.conf.j2
        dest: /etc/otterwiki/otterwiki.conf

    - name: Start and enable OtterWiki service
      systemd:
        name: otterwiki.service
        state: started
        enabled: yes
```

#### Deploy Raphael Mapper

```yaml
---
- name: Deploy Raphael Mapper
  hosts: orin-nano
  become: yes
  tasks:
    - name: Install Python dependencies
      pip:
        name:
          - fastapi
          - uvicorn
          - astor
        state: present

    - name: Copy Raphael Mapper code
      copy:
        src: raphael_mapper/
        dest: /opt/raphael-mapper

    - name: Create virtual environment
      virtualenv:
        path: /opt/raphael-mapper/venv
        python: /usr/bin/python3

    - name: Activate virtual environment and install dependencies
      command: |
        source /opt/raphael-mapper/venv/bin/activate
        pip install -r requirements.txt

    - name: Start and enable Raphael Mapper service
      systemd:
        name: raphael-mapper.service
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **OtterWiki:** A web-based Markdown editor and version control system for collaborative documentation.
- **AST:** Abstract Syntax Tree, a tree representation of the syntactic structure of source code.
- **LLM:** Large Language Model, a type of deep learning model designed to understand and generate human-like text.
- **RAG:** Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based approaches to improve the quality of generated text.
- **FastAPI:** A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **UVicorn:** An ASGI server implementation for Python, used to serve FastAPI applications.
- **SSH:** Secure Shell, a network protocol that provides secure encrypted communication between two computers.
- **Git:** A distributed version control system for tracking changes in source code during software development.
- **Systemd:** A system and service manager for Linux operating systems, used to manage services and processes.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 05:09 PM EST.*
