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

- **Installs** `docker-compose-v2` via apt if not already present.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` with owner `maynard` and mode `2775` (setgid ensures new files inherit the group).
- **Deploys** the `docker-compose.yml` file with the full service definition.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` to prevent permission drift.
- **Handler**: if the compose file changes, it triggers `docker compose up -d --force-recreate` to apply the new config.

### RAG Integration (`sync_rag.py`)

OtterWiki pages are ingested into the homelab's RAG pipeline. The `sync_rag.py` script in `lab-runner` SSHes into the wiki host, retrieves page content as JSON, redacts secrets via `redact_text()`, and indexes the results into Qdrant. This means every wiki page is searchable by the AI assistant. The sync runs on every commit and supports incremental updates—deleted document paths are sent so stale vectors are pruned.

---

## 3. How It Is Deployed and Wired Together

### Port and Network Flow

1. A request to `http://wiki.home:8080` hits the **orin-nano** host.
2. Docker's port mapping forwards traffic from host port **8080** to container port **80** (OtterWiki's internal HTTP server).
3. Pi-hole (configured in `pihole.yml`) resolves `wiki.home` to the orin-nano IP address.

### Data Flow

- **Writes**: User edits → OtterWiki auto-commits to `/app-data/repository` → persisted on host at `/opt/otterwiki/app-data`.
- **RAG sync**: `sync_rag.py` → SSH to wiki host → JSON page dump → `redact_text()` → Qdrant vector store on orin-nano (port **6333**).

### Migration Procedure

The runbook (`migrate-otterwiki.md`) documents a four-step process for moving OtterWiki to a new node:

1. **Stop** the container on the source node with `docker-compose down`.
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### Systemd and Process Management

OtterWiki itself runs inside Docker, so there is no dedicated systemd unit for the wiki process. Instead, the **Docker daemon** (`docker.service`) manages container lifecycle. The `restart: unless-stopped` policy ensures the container survives reboots. The Ansible playbook explicitly enables and starts `docker.service` before deploying the stack.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | Wiki pages are indexed into Qdrant so the AI can retrieve and cite them during conversations. |
| **UID/GID** | User ID / Group ID | Container runs as UID 1000 (`maynard`); rsync must preserve these during migration. |
| **setgid** | Set Group ID (mode `2775`) | Ensures all new files in `app-data` inherit the `maynard` group, preventing permission issues. |
| **IaC** | Infrastructure as Code | The Ansible playbook makes OtterWiki deployment reproducible and version-controlled. |
| **SSH** | Secure Shell | Used by `sync_rag.py` to remotely fetch wiki page content for indexing. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to the correct node IP. |
| **rsync** | Remote Sync | Preserves file attributes, permissions, and hard links during node-to-node migration. |
| **JSON** | JavaScript Object Notation | Data format used to transport wiki page content between the SSH command and the RAG indexer. |
| **API** | Application Programming Interface | OtterWiki exposes a web interface; the RAG pipeline consumes its content programmatically. |
| **KV** | Key-Value | Qdrant stores document vectors as key-value pairs for fast similarity search. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 10:56 AM EST.*
