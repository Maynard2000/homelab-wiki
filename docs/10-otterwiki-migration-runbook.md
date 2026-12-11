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
- **Enforces ownership** recursively on `app-data`.
- A **handler** (`Recreate OtterWiki container`) fires `--force-recreate` whenever the compose file changes.

### RAG Integration (`sync_rag.py`)

OtterWiki is a source for the homelab's RAG pipeline. The `sync_rag.py` script SSHes into the wiki host, pulls page content as JSON, redacts secrets, and indexes the text into Qdrant. It also sends deleted document paths during incremental syncs so stale vectors are pruned. This means anything you write in the wiki becomes searchable by Raphael's AI tools.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
User / wiki_write tool
        │
        ▼
  OtterWiki (port 8080)
        │  auto-commits to
        ▼
  /app-data/repository (Git)
        │  bind-mounted from host
        ▼
  /opt/otterwiki/app-data (orin-nano disk)
        │  read by
        ▼
  sync_rag.py ──► Qdrant (port 6333)
```

### Port Map

| Service | Port | Protocol |
|---|---|---|
| OtterWiki (host) | 8080 | HTTP |
| OtterWiki (container) | 80 | HTTP |
| Qdrant | 6333 | HTTP/gRPC |

### Migration Procedure

If you ever need to move OtterWiki to a new node, the runbook (`migrate-otterwiki.md`) prescribes four steps:

1. **Stop** the container on the source node:
   ```bash
   docker-compose -f /opt/otterwiki/docker-compose.yml down
   ```
2. **Sync data** with rsync, preserving UIDs:
   ```bash
   rsync -aHAX --numeric-ids /opt/otterwiki/app-data/ user@target:/opt/otterwiki/app-data/
   ```
3. **Update Ansible** — change `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then dry-run with `--check --diff`.
4. **Verify** that `http://wiki.home` loads correctly, then clean up the old host.

### Systemd & Process Management

OtterWiki itself runs inside Docker, so it is not a standalone systemd unit. However, the playbook ensures the **Docker daemon** (`docker.service`) is enabled and started. Docker's own restart policy (`unless-stopped`) handles container lifecycle after boot. The Ansible handler provides idempotent recreation when configuration drifts.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki pages are indexed into Qdrant so Raphael can retrieve wiki content when answering questions — grounding AI responses in your own documentation. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is declarative Ansible; no manual SSH steps needed to reproduce or migrate it. |
| **UID / GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`) to match host permissions; mismatched IDs cause permission-denied errors on the bind mount. |
| **setgid** | Set Group ID (mode bit `2`) | The `2775` mode ensures any new file created in `app-data` inherits the `maynard` group, preventing permission drift. |
| **rsync** | Remote Sync | Used during migration to copy the Git-backed wiki data between nodes while preserving ownership and special files (`-aHAX --numeric-ids`). |
| **gRPC** | gRPC Remote Procedure Call | Qdrant exposes a gRPC endpoint alongside HTTP; `sync_rag.py` may use either to push vectors. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to `orin-nano`'s IP; the migration runbook requires updating Pi-hole's upstream IP when the wiki moves. |
| **bind mount** | Bind Mount (Docker volume) | Maps a host directory into the container so data survives container recreation — critical for wiki persistence. |
| **idempotent** | Idempotent (Ansible concept) | Running the playbook multiple times produces the same result without side effects; the handler only fires on actual changes. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 08:24 AM EST.*
