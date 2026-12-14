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
- **Curate Wiki Tool:** Discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH

### Raphael Mapper Components

- **FastAPI Service:** Parses source repositories into AST, Web Contract Maps, and Config Key Maps
- **Code-Editing Pipeline:** Enables code analysis tasks with reduced context-window consumption

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **OtterWiki:** Port `8080` for web interface
- **Raphael Mapper:** Port `8003` for FastAPI service

### Systemd Units

#### OtterWiki Service (`otterwiki.service`)

```ini
[Unit]
Description=OtterWiki Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /home/raphael/otterwiki/run.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Raphael Mapper Service (`raphael-mapper.service`)

```ini
[Unit]
Description=Raphael Mapper Service
After=network.target

[Service]
User=raphael
Group=raphael
ExecStart=/usr/bin/python3 /home/raphael/raphael-mapper/run.py
Restart=always

[Install]
WantedBy=multi-user.target
```

### Ansible Playbooks

#### `otterwiki.yml`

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

    - name: Install OtterWiki
      pip:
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

#### `raphael-mapper.yml`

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

    - name: Install Raphael Mapper
      pip:
        name: raphael-mapper
        state: present

    - name: Configure Raphael Mapper
      template:
        src: raphael-mapper.conf.j2
        dest: /etc/raphael-mapper/raphael-mapper.conf

    - name: Start and enable Raphael Mapper service
      systemd:
        name: raphael-mapper.service
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **OtterWiki:** A human-readable documentation hub accessible via a web interface.
- **AST:** Abstract Syntax Tree, a tree representation of the abstract syntactic structure of source code written in a programming language.
- **Web Contract Maps:** A structured representation of web contracts, likely used for API documentation.
- **Config Key Maps:** A structured representation of configuration keys, useful for configuration management.
- **LLM:** Large Language Model, a type of deep learning model that has been trained on a vast corpus of text to understand and generate human-like text.
- **RAG:** Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based approaches to improve the quality of generated text.
- **Scout & Surgeon:** A code-editing pipeline designed to improve code analysis tasks by reducing context-window consumption.
- **FastAPI:** A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **SSH:** Secure Shell, a network protocol that provides secure encrypted communication between two computers over an insecure network.
- **Git:** A distributed version control system that tracks changes to source code during software development.
- **Markdown:** A plain text formatting syntax designed to be easy to read and write, and easy to convert to HTML and other formats.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 07:13 PM EST.*
