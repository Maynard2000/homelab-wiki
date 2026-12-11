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

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will always bring it back after a reboot or crash.

### Ansible Playbook (`otterwiki.yml`)

The playbook automates the full lifecycle on `orin-nano`:

- **Installs** `docker-compose-v2` via apt.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` with owner `maynard` and mode `2775` (setgid ensures new files inherit the group).
- **Deploys** the `docker-compose.yml` file.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- A **handler** (`Recreate OtterWiki container`) fires `--force-recreate` whenever the compose file changes.

### RAG Integration (`sync_rag.py`)

OtterWiki is a first-class source for the homelab's RAG pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents via SSH into the wiki host, parses them as JSON, redacts sensitive text, and indexes them alongside `homelab-iac` and `lab-runner` repo docs into **Qdrant**. A hash cache tracks which documents changed since the last sync, enabling incremental updates. Recent commits added deletion-aware syncing—deleted document paths are now sent during incremental syncs so stale entries are pruned from the vector store.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

1. **Author writes** a page via the OtterWiki web UI or the `wiki_write` tool.
2. **OtterWiki** auto-commits the Markdown file to its internal Git repo at `/app-data/repository`.
3. **`sync_rag.py`** SSHes into the wiki host, retrieves page content as JSON, redacts secrets, and upserts vectors into Qdrant on `orin-nano` (port `6333`).
4. **RAG search** queries Qdrant to surface relevant wiki pages during Raphael conversations.

### Port Map

| Service | Port | Protocol |
|---|---|---|
| OtterWiki (host) | 8080 | HTTP |
| Qdrant | 6333 | HTTP/gRPC |

### Migration Runbook

If you need to move OtterWiki to a new node, follow the documented four-step process:

1. **Stop** the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`.
2. **Sync data** with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `ansible-playbook --check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### Systemd & Process Management

OtterWiki itself runs inside Docker, so there is no dedicated systemd unit for the wiki process. The playbook ensures the **Docker** systemd unit (`docker.service`) is enabled and started. Docker's `unless-stopped` restart policy handles container lifecycle. The Ansible handler provides idempotent recreation when configuration drifts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki pages are indexed into Qdrant so Raphael can retrieve and cite them during conversations. |
| **UID / GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`); matching host ownership prevents permission errors. |
| **setgid** | Set Group ID (mode `2775`) | Ensures all new files in `app-data` inherit the `maynard` group automatically. |
| **IaC** | Infrastructure as Code | The Ansible playbook makes OtterWiki deployment fully reproducible and version-controlled. |
| **rsync** | Remote Sync | Used during migrations to copy wiki data between nodes while preserving permissions. |
| **DNS** | Domain Name System | `wiki.home` resolves via Pi-hole DNS to `orin-nano`'s IP; migration requires updating the Pi-hole upstream. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to pull wiki content from the container host for indexing. |
| **gRPC** | gRPC Remote Procedure Call | Qdrant exposes gRPC on port 6333 for high-performance vector queries. |
| **bind mount** | Bind Mount (Docker volume) | Maps a host directory into the container so wiki data persists across container rebuilds. |
| **idempotent** | Idempotent (Ansible concept) | Running the playbook multiple times produces the same result without side effects. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 12:11 PM EST.*
