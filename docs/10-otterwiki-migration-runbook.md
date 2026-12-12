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
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard` with mode `2775`.
- **Deploys** the `docker-compose.yml` file with the full service definition.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- **Handler**: if the compose file changes, it triggers `--force-recreate` to rebuild the container with the new config.

### RAG Integration (`sync_rag.py`)

OtterWiki is a source of knowledge for the lab's RAG pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents by SSH-ing into the wiki host and running a command that returns JSON page paths and text. These documents are tagged with `"source": "otterwiki"` and merged alongside `homelab-iac` and `lab-runner` repo docs. The sync runs on every commit (per commit `aafa184`), and deleted document paths are also sent during incremental syncs (per commit `dfe0085`), keeping the vector store in sync with the wiki's current state.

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
  /opt/otterwiki/app-data/repository  (Git-backed Markdown)
        │
        │  SSH + JSON query
        ▼
  sync_rag.py (lab-runner)
        │
        ▼
  Qdrant vector store (port 6333 on orin-nano)
```

### Port and Network Map

- **8080** on `orin-nano` → container port 80 (OtterWiki web UI and API)
- Pi-hole DNS resolves `wiki.home` to `orin-nano`'s IP (the `pihole.yml` playbook holds the upstream IP reference)

### Migration Procedure

If you ever need to move OtterWiki to a new node, the runbook (`migrate-otterwiki.md`) prescribes four steps:

1. **Stop** the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync data** with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`
4. **Verify** that `http://wiki.home` loads and logins work, then clean up the old host

### Systemd and Process Management

OtterWiki itself runs inside Docker, not as a native systemd unit. The Docker daemon (`docker.service`) is the systemd unit that must be enabled. Docker's `unless-stopped` restart policy handles container lifecycle. The Ansible playbook ensures Docker is started and the compose stack is up on every run.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki pages are indexed into Qdrant so the AI assistant can retrieve and cite wiki content when answering questions. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to the correct node IP; updating it is part of any migration. |
| **UID / GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`); `rsync --numeric-ids` preserves these during migration to avoid permission breakage. |
| **SSH** | Secure Shell | `sync_rag.py` uses SSH to query the wiki host remotely and pull page content as JSON. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is declarative—defined in `otterwiki.yml` and reproducible on any node. |
| **setgid** | Set Group ID (mode bit `2xxx`) | The `2775` permission ensures new files in `app-data` inherit the `maynard` group, preventing permission drift. |
| **API** | Application Programming Interface | OtterWiki exposes a web API that tools like `wiki_write` use to create/edit pages programmatically. |
| **JSON** | JavaScript Object Notation | The wire format for wiki document data exchanged between the wiki host and `sync_rag.py`. |
| **TTL** | Time To Live | Relevant in DNS caching—if `wiki.home` resolves to a stale IP after migration, cached TTLs may need to expire. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 07:47 PM EST.*
