# Service Deep-Dive: OtterWiki

## 1. What Is Installed and Configured

OtterWiki is a lightweight, self-hosted wiki service running as a Docker container on the **orin-nano** node. It serves the homelab's internal knowledge base at `http://wiki.home` on port **8080**. The entire stack is managed through Ansible playbooks in the `homelab-iac` repository and uses a bind-mounted directory for persistent data storage.

| Attribute | Value |
|---|---|
| **Service** | OtterWiki (`redimp/otterwiki:2`) |
| **Host node** | `orin-nano` |
| **URL** | `http://wiki.home` |
| **Port** | 8080 (host) → 80 (container) |
| **Data directory** | `/opt/otterwiki/app-data` |
| **Compose file** | `/opt/otterwiki/docker-compose.yml` |
| **Ansible playbook** | `~/homelab-iac/playbooks/otterwiki.yml` |
| **Container user/group** | UID 1000 / GID 1000 (`maynard`) |
| **Directory permissions** | `2775` (setgid, owner+group rwx) |

---

## 2. What Each Component Does in Plain English

### OtterWiki Container

OtterWiki is a Markdown-based wiki engine. It stores all pages as files in a Git-backed repository inside the container at `/app-data/repository`. When you write or edit a page through the web UI (or via the `wiki_write` tool), changes are auto-committed to that repository. This gives you version history, easy backups, and human-readable content on disk.

### Docker Compose Stack

The `docker-compose.yml` defines a single service called `otterwiki`. It pulls the `redimp/otterwiki:2` image, maps host port 8080 to the container's internal port 80, and bind-mounts `/opt/otterwiki/app-data` from the host into `/app-data` inside the container. The container is set to `restart: unless-stopped`, so Docker will bring it back automatically after a reboot or crash.

### Ansible Playbook (`otterwiki.yml`)

The playbook automates the full lifecycle:

1. **Installs `docker-compose-v2`** via apt if not already present.
2. **Creates the directory structure** (`/opt/otterwiki` and `/opt/otterwiki/app-data`) with the correct ownership (`maynard:maynard`) and setgid permissions (`2775`).
3. **Writes the `docker-compose.yml`** to disk. If the file content changes, a handler fires to force-recreate the container.
4. **Ensures Docker is enabled and running** as a systemd service.
5. **Brings the stack up** with `docker compose up -d --remove-orphans`.
6. **Enforces ownership recursively** on `app-data` to prevent permission drift.

### Pi-hole Integration

The `pihole.yml` playbook contains an upstream IP reference pointing to the node running OtterWiki. This is how DNS resolution for `wiki.home` reaches the correct host. When migrating OtterWiki to a new node, this IP must be updated alongside the `hosts:` directive in `otterwiki.yml`.

---

## 3. How It Is Deployed and Wired Together

### Deployment Flow

```
homelab-iac repo
├── inventory.ini          ← defines orin-nano host
├── playbooks/
│   ├── otterwiki.yml      ← deploys & manages the container
│   └── pihole.yml         ← points DNS upstream to wiki host IP
└── docs/runbooks/
    └── migrate-otterwiki.md
```

Running `ansible-playbook -i ~/homelab-iac/inventory.ini ~/homelab-iac/playbooks/otterwiki.yml` executes the full deployment. A `--check --diff` dry run is recommended before applying live changes.

### Port and Network Wiring

| Layer | Detail |
|---|---|
| **DNS** | Pi-hole resolves `wiki.home` → orin-nano IP |
| **Reverse proxy / direct** | Port 8080 on orin-nano is exposed directly (no reverse proxy layer documented) |
| **Container** | Docker maps `8080:80` so the wiki is reachable at `http://wiki.home:8080` or via port-forwarding at the DNS level |

### Data Flow

```
User browser → http://wiki.home:8080
       │
       ▼
  Docker (orin-nano)
  ┌─────────────────────────┐
  │  otterwiki:2 container  │
  │  listens on :80         │
  │  reads/writes /app-data │
  └───────────┬─────────────┘
              │ bind mount
              ▼
  /opt/otterwiki/app-data/
  └── repository/   ← Git-backed Markdown pages
```

All page content lives on the host filesystem under `/opt/otterwiki/app-data/repository`. The `wiki_write` tool (used by Raphael) writes directly into this path, and changes are auto-committed by OtterWiki's internal Git integration.

### Migration Procedure (Summary)

If the wiki needs to move to a new node, the documented runbook prescribes four steps:

1. **Stop** the container on the source (`docker-compose down`) to prevent SQLite/Git corruption.
2. **Sync** `/opt/otterwiki/app-data/` to the target with `rsync -aHAX --numeric-ids` to preserve UIDs and group permissions.
3. **Update** `hosts:` in `otterwiki.yml` and the upstream IP in `pihole.yml`, then verify with `--check --diff`.
4. **Verify** that `http://wiki.home` loads and logins work before cleaning up the old host.

### Systemd and Restart Behavior

Docker itself runs as a systemd unit (`docker.service`) on orin-nano. The OtterWiki container uses Docker's `restart: unless-stopped` policy, meaning it will be restarted automatically by the Docker daemon on boot or unexpected exit. There is no separate systemd unit for OtterWiki itself—Docker Compose manages the container lifecycle.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-06 10:36 UTC.*
