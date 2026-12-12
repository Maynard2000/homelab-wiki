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
- **Creates** `/opt/otterwiki` and `/opt/otterwiki/app-data` owned by `maynard` with mode `2775`.
- **Deploys** the compose file with the full service definition.
- **Ensures** the Docker systemd service is enabled and running.
- **Brings up** the stack with `docker compose up -d --remove-orphans`.
- **Enforces ownership** recursively on `app-data` after startup.
- **Handler**: if the compose file changes, it triggers `--force-recreate` to pick up the new config.

### RAG Integration (`sync_rag.py`)

OtterWiki is wired into the lab's Retrieval-Augmented Generation pipeline. The `sync_rag.py` script in `lab-runner` collects wiki documents by SSHing into the wiki host, fetching page content as JSON, and redacting sensitive text before indexing. This means everything written in OtterWiki becomes searchable by the AI assistant through Qdrant vector storage.

---

## 3. How It Is Deployed and Wired Together

### Data Flow

```
User/Tool → http://wiki.home:8080 → Docker (port 80 in container)
                                          ↓
                              /app-data/repository (Git-backed)
                                          ↓
                              /opt/otterwiki/app-data (host bind-mount)
```

### RAG Sync Flow

```
lab-runner sync_rag.py
  → SSH to wiki host, fetch page JSON
  → redact_text() strips secrets
  → index into Qdrant (port 6333 on orin-nano)
```

### Migration Procedure

If you need to move OtterWiki to a new node, the runbook (`migrate-otterwiki.md`) prescribes:

1. **Stop** the container on the source: `docker-compose -f /opt/otterwiki/docker-compose.yml down`
2. **Sync** data with `rsync -aHAX --numeric-ids` to preserve UIDs/GIDs
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`
4. **Verify** with `ansible-playbook --check --diff`, then apply and confirm `http://wiki.home` loads

### Port Map on `orin-nano`

| Service | Port |
|---|---|
| OtterWiki | 8080 |
| Qdrant (RAG) | 6333 |
| STT Sidecar | 8001 |
| TTS Sidecar | 8880 |
| RAG API | 8002 |

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| TLA / Term | Full Name | Why It Matters Here |
|---|---|---|
| **RAG** | Retrieval-Augmented Generation | OtterWiki content is indexed into Qdrant so the AI can retrieve and cite wiki pages when answering questions. |
| **UID/GID** | User ID / Group ID | The container runs as UID 1000 (`maynard`); permissions must match on the host bind-mount or the wiki can't write. |
| **setgid** | Set Group ID (mode `2775`) | Ensures new files in `app-data` inherit the group ownership automatically. |
| **bind-mount** | Docker volume bind | Maps a host directory into the container so data survives container recreation. |
| **IaC** | Infrastructure as Code | The entire OtterWiki deployment is declarative in Ansible—no manual `docker run` commands needed. |
| **rsync** | Remote Sync | Used during migration to copy the wiki's data directory while preserving permissions and hard links. |
| **DNS** | Domain Name System | Pi-hole resolves `wiki.home` to `orin-nano`'s IP; migration requires updating that record. |
| **JSON** | JavaScript Object Notation | The format used to transport wiki page content from the SSH fetch to the RAG indexer. |
| **SSH** | Secure Shell | The transport `sync_rag.py` uses to pull wiki content remotely. |
| **NVMe** | Non-Volatile Memory Express | `orin-nano` uses NVMe storage for fast I/O on the wiki's Git repository and Qdrant vectors. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-11 11:36 PM EST.*
