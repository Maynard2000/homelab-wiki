# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted Markdown wiki running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through the Ansible playbook `otterwiki.yml` in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

| Attribute | Value |
|---|---|
| **Service** | OtterWiki (`redimp/otterwiki:2`) |
| **Host node** | `orin-nano` |
| **URL** | `http://wiki.home` |
| **Port** | 8080 (host) → 80 (container) |
| **Data directory** | `/opt/otterwiki/app-data` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Ansible playbook** | `homelab-iac/playbooks/otterwiki.yml` |
| **Container user/group** | UID 1000 / GID 1000 (`maynard`) |
| **Directory permissions** | `2775` (setgid, owner+group rwx) |
| **Restart policy** | `unless-stopped` |
| **Timezone** | `America/New_York` |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back after a reboot or crash without manual intervention.

### Ansible Playbook (`otterwiki.yml`)

The playbook automates the full lifecycle:

- **Installs** `docker-compose-v2` via apt.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` with owner `maynard` and mode `2775` (setgid ensures new files inherit the group).
- **Deploys** the `docker-compose.yml` file.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- A **handler** (`Recreate OtterWiki container`) triggers `--force-recreate` whenever the compose file changes.

### RAG Integration (`sync_rag.py`)

OtterWiki content feeds directly into the homelab's Retrieval-Augmented Generation pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents by SSH-ing into the wiki host, fetching page content as JSON, and redacting sensitive text before indexing. This means anything written in the wiki becomes searchable by the AI assistant.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
User/AI writes page
  → OtterWiki web UI (port 8080)
    → Git commit in /app-data/repository
      → sync_rag.py SSHes to host, pulls page text
        → Redacts secrets → indexes into Qdrant (port 6333)
```

### Port Map

- **8080** (host) → **80** (container): HTTP access to the wiki UI and API.
- Pi-hole DNS resolves `wiki.home` to the `orin-nano` IP address.

### Migration Path

The runbook (`migrate-otterwiki.md`) documents a four-step process for moving OtterWiki to a new node:

1. **Stop** the container on the source node with `docker-compose down`.
2. **Sync** `/opt/otterwiki/app-data/` via `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** the `hosts:` field in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### Key File Paths

- `/opt/otterwiki/docker-compose.yml` — container definition
- `/opt/otterwiki/app-data/` — persistent wiki data (Git repo + config)
- `~/homelab-iac/playbooks/otterwiki.yml` — Ansible deployment playbook
- `~/homelab-iac/playbooks/pihole.yml` — DNS entry pointing `wiki.home` to orin-nano

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | Wiki content is indexed into a vector DB so the AI can retrieve and cite it during conversations. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to the correct node IP so you can reach the wiki by name. |
| **UID/GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`); permissions must match on the host for file access. |
| **setgid** | Set Group ID (mode `2775`) | Ensures all new files in `app-data` inherit the `maynard` group, preventing permission drift. |
| **rsync** | Remote Sync | Used during migration to copy wiki data between nodes while preserving ownership and permissions. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is declarative in Ansible—no manual `docker run` commands needed. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to pull wiki page content from the remote host for indexing. |
| **API** | Application Programming Interface | OtterWiki exposes an HTTP API that both the web UI and automation tools use to read/write pages. |
| **HTTP** | HyperText Transfer Protocol | The protocol OtterWiki serves on port 80 (mapped to 8080 on the host). |
| **KV** | Key-Value | Qdrant stores document embeddings as key-value pairs for fast vector similarity search. |

**Why this matters:** OtterWiki is the human-readable knowledge layer of the homelab. Every page written here becomes part of the AI's memory through RAG indexing, creating a feedback loop where documentation improves AI responses, and AI responses improve documentation.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 04:39 AM EST.*
