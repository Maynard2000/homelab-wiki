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

The playbook automates the full lifecycle:

- **Installs** `docker-compose-v2` via apt.
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` with owner `maynard` and setgid permissions (`2775`).
- **Deploys** the `docker-compose.yml` file from inline content.
- **Ensures** the Docker systemd service is enabled and running.
- **Starts** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- A **handler** (`Recreate OtterWiki container`) fires `--force-recreate` whenever the compose file changes.

### RAG Integration (`sync_rag.py`)

OtterWiki content feeds directly into the homelab's RAG pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents via SSH into the wiki host, retrieves page content as JSON, redacts secrets, and indexes everything into **Qdrant** (the vector database). This means any page you write in OtterWiki becomes searchable by Raphael's AI tools. The sync runs on every commit and supports incremental updates, including deletion of removed document paths.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
User edits page (web UI or wiki_write tool)
  → OtterWiki auto-commits to /app-data/repository (Git)
    → sync_rag.py SSHes into orin-nano, pulls page JSON
      → Text is redacted, chunked, embedded
        → Vectors upserted into Qdrant (port 6333)
          → Raphael queries Qdrant for context-aware answers
```

### Port Map

- **8080** — OtterWiki web UI (host) → 80 (container). Pi-hole DNS resolves `wiki.home` to `orin-nano`'s IP on this port.
- **6333** — Qdrant vector DB on `orin-nano`, consumed by `sync_rag.py` and Raphael's retrieval layer.

### Migration Path

If `orin-nano` ever needs to be replaced, the runbook (`migrate-otterwiki.md`) prescribes a four-step process:

1. **Stop** the container on the source node with `docker-compose down`.
2. **Rsync** `/opt/otterwiki/app-data/` to the target, preserving UIDs (`rsync -aHAX --numeric-ids`).
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then dry-run with `--check --diff`.
4. **Verify** that `http://wiki.home` loads and logins work, then clean up the old host.

### Systemd & Process Management

OtterWiki itself runs inside Docker, so it is not a standalone systemd unit. However, the **Docker daemon** (`docker.service`) is managed by systemd and the playbook ensures it is `enabled: true` and `state: started`. The `unless-stopped` restart policy means the container survives reboots without any additional systemd wrapper.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki pages are indexed into Qdrant so Raphael can retrieve relevant context before generating answers. Without RAG, the AI has no access to your homelab documentation. |
| **UID** | User Identifier | The container runs as UID 1000 (`maynard`) to match the host user, preventing permission mismatches on bind-mounted files. |
| **GID** | Group Identifier | Paired with UID; setgid (`2775`) ensures new files inherit the group, keeping shared access consistent. |
| **IaC** | Infrastructure as Code | The Ansible playbook `otterwiki.yml` is the single source of truth — no manual `docker run` commands. Re-running the playbook reproduces the exact same state. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to pull wiki content from `orin-nano` without exposing additional network ports. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to `orin-nano`'s IP so you can bookmark a friendly URL instead of an IP address. |
| **JSON** | JavaScript Object Notation | The wiki content is exchanged as JSON between the SSH command and `sync_rag.py` for structured parsing. |
| **rsync** | Remote Sync | Used during migration to copy the Git-backed wiki data directory while preserving permissions and hard links. |
| **setgid** | Set Group ID (bit `2775`) | The `2` prefix on `2775` makes new files/dirs inherit the parent group — critical for Docker bind mounts where container and host users must share access. |
| **KV** | Key-Value | Qdrant stores embedded vectors as key-value pairs where the key is a document chunk ID and the value is the embedding plus metadata. |
| **TTL** | Time to Live | Docker's restart policy and DNS cache TTLs both affect how quickly changes propagate after a migration or config update. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 03:26 AM EST.*
