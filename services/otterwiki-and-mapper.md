# Service Deep-Dive: OtterWiki & AST Repo Mapper

## Overview

Two services power the homelab's knowledge and code-intelligence layers. **OtterWiki** is the living documentation hub at `http://wiki.home` — a Dockerized Markdown wiki backed by Git. **`raphael-mapper`** is a stateless FastAPI microservice that parses source repositories into an Abstract Syntax Tree (AST), Web Contract Map, and Config Key Map, enabling token-efficient code inspection (~1.5k–3k tokens instead of full-file reads).

---

## Node Inventory

| Node (`IP`) | Role |
| :--- | :--- |
| `wiki host` (`WIKI_HOST`) | OtterWiki container |
| `agx-orin` (`192.168.1.116`) | LLM inference, mapper host |
| `z170n` (`192.168.1.103`) | Embedding model serving |
| `sandbox` (`192.168.1.99`) | Vector store & indexer |

---

## OtterWiki (`http://wiki.home`)

### What It Is

A Dockerized Markdown wiki serving as the homelab's documentation layer. Content lives as `.md` files in a Git-backed repository at `/opt/otterwiki/app-data/repository` on the host, with a SQLite database for metadata.

### Deployment Details

| Aspect | Detail |
| :--- | :--- |
| **Ansible Playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Data directory** | `/opt/otterwiki/app-data/` (bind-mounted) |
| **Git repo path** | `/opt/otterwiki/app-data/repository` |
| **Permissions** | Group `2775` (setgid) on app-data |

### Service Registration

OtterWiki runs as a systemd-managed service on port **8080**:

- **Unit:** `otterwiki.service`
- **Port:** `8080`
- **State:** `enabled`

Other co-located services on the same host:

- **`raphael-mapper.service`** — port `8003`, enabled
- **`raphael-router.service`** — port `8085`, enabled
- **`raphael-tts.service`** — port `8880`, enabled

## RAG Knowledge Hits

## Canonical Git Files

### wiki_write.py
This script handles the creation or update of Markdown pages in the OtterWiki repository. It ensures that the page path and content are valid, encodes the content in base64, and commits the changes to the Git repository.

### curate_wiki.py
This script is responsible for discovering new wiki subjects, curating pages with TLA/concept learning sections, and inspecting/reorganizing the wiki topology. It uses various helper functions to interact with the OtterWiki repository and other services.

### _wiki_planner.py
This module includes functions for reading files, interacting with Git repositories, and selecting LLM URLs. It is used by other scripts to perform tasks related to the OtterWiki repository and the homelab's infrastructure.

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **OtterWiki:** A Dockerized Markdown wiki serving as the homelab's documentation layer.
- **AST:** Abstract Syntax Tree, a tree representation of the syntactic structure of source code.
- **Web Contract Map:** A map of web contracts, likely used for API documentation.
- **Config Key Map:** A map of configuration keys, used for managing configuration settings.
- **TLA:** Three-Letter Acronym, a common convention for acronyms in technical writing.
- **LLM:** Large Language Model, a type of deep learning model that can understand and generate human-like text.
- **Git:** A distributed version control system for tracking changes in source code during software development.
- **Docker:** A platform that uses OS-level virtualization to package and run applications inside software containers.
- **systemd:** A system and service manager for Linux operating systems.
- **FastAPI:** A modern, fast (high-performance), web framework for building APIs with Python 3.7+ based on standard Python type hints.
- **Base64:** A binary-to-text encoding scheme that represents binary data in an ASCII string format by translating it into a radix-64 representation.

These terms and concepts are essential for understanding the architecture and functionality of the homelab's services.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:27 AM EST.*
