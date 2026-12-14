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
- **Curate Tool:** Discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH

### Raphael Mapper Components

- **FastAPI Service:** Runs on port `8003` and parses source repositories into AST, Web Contract Maps, and Config Key Maps
- **Python AST Parsing:** Uses the stdlib `ast` module to produce structured representations of Python source code

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **OtterWiki:** Port `8080`
- **Raphael Mapper:** Port `8003`

### systemd Units

- **OtterWiki:** `otterwiki.service`
- **Raphael Mapper:** `raphael-mapper.service`

### Ansible Playbooks

OtterWiki and `raphael-mapper` are deployed using Ansible playbooks. The playbooks handle the installation, configuration, and management of the services.

#### Example Playbook Snippets

**OtterWiki Playbook:**

```yaml
- name: Install OtterWiki
  hosts: orin-nano
  tasks:
    - name: Ensure OtterWiki is installed
      apt:
        name: otterwiki
        state: present

    - name: Configure OtterWiki
      template:
        src: otterwiki.conf.j2
        dest: /etc/otterwiki/otterwiki.conf
        owner: otterwiki
        group: otterwiki
        mode: '0644'

    - name: Start and enable OtterWiki service
      systemd:
        name: otterwiki
        state: started
        enabled: yes
```

**Raphael Mapper Playbook:**

```yaml
- name: Install Raphael Mapper
  hosts: orin-nano
  tasks:
    - name: Ensure FastAPI is installed
      pip:
        name: fastapi
        state: present

    - name: Ensure uvicorn is installed
      pip:
        name: uvicorn
        state: present

    - name: Configure Raphael Mapper
      template:
        src: raphael-mapper.conf.j2
        dest: /etc/raphael-mapper/raphael-mapper.conf
        owner: raphael-mapper
        group: raphael-mapper
        mode: '0644'

    - name: Start and enable Raphael Mapper service
      systemd:
        name: raphael-mapper
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **OtterWiki:** A human-readable documentation hub accessible via a web interface.
- **AST:** Abstract Syntax Tree, a tree representation of the syntactic structure of source code.
- **LLM:** Large Language Model, a type of deep learning model designed to understand and generate human-like text.
- **RAG:** Retrieval-Augmented Generation, a method that combines retrieval-based and generation-based approaches to improve the quality of generated text.
- **Scout & Surgeon:** A code-editing pipeline designed to inspect multi-file projects efficiently.
- **FastAPI:** A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **uvicorn:** An ASGI server implementation for Python, used to run FastAPI applications.
- **systemd:** A system and service manager for Linux operating systems.
- **Ansible:** An automation tool for configuration management, application deployment, and task automation.

---
*Curated by Raphael from Git + RAG on 2026-12-13 09:26 PM EST.*
