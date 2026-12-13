# OtterWiki & AST Repo Mapper

## Purpose & Architecture

OtterWiki and `raphael-mapper` are integral components of the homelab's infrastructure, designed to enhance documentation and code intelligence. OtterWiki serves as a human-readable documentation hub accessible at `http://wiki.home`, while `raphael-mapper` is a stateless FastAPI microservice that parses source repositories into Abstract Syntax Trees (AST), Web Contract Maps, and Config Key Maps on-the-fly.

OtterWiki provides a version-controlled Markdown wiki that Raphael curates automatically. Pages are committed to a Git repository and served via OtterWiki's built-in web server. The `curate_wiki` tool discovers new subjects from Git diffs and RAG hits, synthesizes content using an LLM, and publishes pages via `wiki_write` over SSH.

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
- **Git Backend:** Pages stored in a Git repository (`WIKI_REPO`), committed with author `Raphael <raphael@homelab.local>`
- **SSH Access:** Used by `wiki_write` to commit changes to the Git repository.

### Raphael Mapper Components

- **FastAPI Service:** Runs on port `8003` and provides an API for parsing source repositories.
- **AST Parsing:** Uses Python's `ast` module to parse Python source code.
- **Web Contract Maps:** Generates structured representations of imports, classes, functions, and call graphs.

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **OtterWiki:** Listens on port `8080` for HTTP requests.
- **Raphael Mapper:** Listens on port `8003` for API requests.

### systemd Units

- **OtterWiki:** Managed by `otterwiki.service`
- **Raphael Mapper:** Managed by `raphael-mapper.service`

### Ansible Playbooks

Ansible playbooks are used to deploy and manage the services. The playbooks include tasks for:

- Installing dependencies
- Configuring environment variables
- Starting and enabling the services
- Managing service restarts

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **OtterWiki:** A human-readable documentation hub.
- **AST:** Abstract Syntax Tree, a tree representation of the abstract syntactic structure of source code.
- **LLM:** Large Language Model, a type of deep learning model that has been trained on a diverse range of text data to understand and generate human-like text.
- **RAG:** Retrieval-Augmented Generation, a technique that combines retrieval-based and generation-based approaches to improve the quality of generated text.
- **SSH:** Secure Shell, a network protocol that provides secure encrypted communication between two computers.
- **FastAPI:** A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **AST Parsing:** The process of converting source code into an AST, which can then be analyzed or manipulated programmatically.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:28 AM EST.*
