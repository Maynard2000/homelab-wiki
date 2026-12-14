# homelab-telemetry

## Purpose & Architecture

The `homelab-telemetry` project aims to provide a lightweight, scalable solution for collecting and visualizing telemetry data from various components in a homelab environment. This data can be used to optimize AI workloads, monitor system health, and gain insights into resource usage.

### Architecture Overview

The architecture consists of three main components:

1. **Telemetry Daemon**: A lightweight Python service that collects telemetry data from various sources in the homelab.
2. **SQLite Collector API**: A RESTful API that stores the collected telemetry data in an SQLite database.
3. **Grafana Dashboard**: A visualization tool that allows users to create custom dashboards to monitor and analyze the telemetry data.

## Configuration & Components

### Telemetry Daemon

The telemetry daemon is a Python service that collects data from various sources such as CPU usage, memory usage, disk I/O, and network statistics. The daemon is configured using a YAML file located at `/etc/homelab-telemetry/config.yaml`.

#### Configuration Example

```yaml
# /etc/homelab-telemetry/config.yaml
sources:
  - name: cpu
    interval: 10
  - name: memory
    interval: 10
  - name: disk
    interval: 60
  - name: network
    interval: 60
```

### SQLite Collector API

The SQLite collector API is a RESTful service that stores the collected telemetry data in an SQLite database. The API is configured using a YAML file located at `/etc/homelab-telemetry/api.yaml`.

#### Configuration Example

```yaml
# /etc/homelab-telemetry/api.yaml
database:
  path: /var/lib/homelab-telemetry/telemetry.db
```

### Grafana Dashboard

The Grafana dashboard is a visualization tool that allows users to create custom dashboards to monitor and analyze the telemetry data. The dashboard is configured using a YAML file located at `/etc/homelab-telemetry/grafana.yaml`.

#### Configuration Example

```yaml
# /etc/homelab-telemetry/grafana.yaml
datasources:
  - name: SQLite
    type: sqlite3
    url: file:///var/lib/homelab-telemetry/telemetry.db
```

## Deployment/Wiring (Ports, Systemd, Playbooks)

### Ports

- **Telemetry Daemon**: Listens on `localhost:8090`
- **SQLite Collector API**: Listens on `localhost:8091`
- **Grafana Dashboard**: Listens on `localhost:3000`

### Systemd

#### Telemetry Daemon

```ini
# /etc/systemd/system/telemetry.service
[Unit]
Description=Homelab Telemetry Daemon
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/telemetry-daemon.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### SQLite Collector API

```ini
# /etc/systemd/system/sqlite-collector.service
[Unit]
Description=Homelab SQLite Collector API
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/sqlite-collector.py
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Grafana Dashboard

```ini
# /etc/systemd/system/grafana.service
[Unit]
Description=Grafana Server
After=network.target

[Service]
User=grafana
Group=grafana
ExecStart=/usr/sbin/grafana-server -config=/etc/grafana/grafana.ini
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

#### Telemetry Daemon

```yaml
# /usr/local/share/ansible/roles/telemetry_daemon/tasks/main.yml
- name: Install Python dependencies
  pip:
    name:
      - psutil
      - requests
    state: present

- name: Copy telemetry daemon script
  copy:
    src: /usr/local/share/ansible/roles/telemetry_daemon/files/telemetry-daemon.py
    dest: /usr/local/bin/telemetry-daemon.py
    mode: '0755'

- name: Enable and start telemetry daemon
  systemd:
    name: telemetry
    enabled: yes
    state: started
```

#### SQLite Collector API

```yaml
# /usr/local/share/ansible/roles/sqlite_collector/tasks/main.yml
- name: Install Python dependencies
  pip:
    name:
      - flask
      - sqlite3
    state: present

- name: Copy SQLite collector script
  copy:
    src: /usr/local/share/ansible/roles/sqlite_collector/files/sqlite-collector.py
    dest: /usr/local/bin/sqlite-collector.py
    mode: '0755'

- name: Enable and start SQLite collector API
  systemd:
    name: sqlite-collector
    enabled: yes
    state: started
```

#### Grafana Dashboard

```yaml
# /usr/local/share/ansible/roles/grafana_dashboard/tasks/main.yml
- name: Install Grafana
  apt:
    name: grafana
    state: present

- name: Enable and start Grafana
  systemd:
    name: grafana-server
    enabled: yes
    state: started

- name: Configure Grafana data source
  copy:
    src: /usr/local/share/ansible/roles/grafana_dashboard/files/grafana.yaml
    dest: /etc/grafana/grafana.ini
    owner: grafana
    group: grafana
    mode: '0644'
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **Grafana**: An open-source platform for monitoring and observability, including dashboards, alerts, and logging.
- **SQLite**: A C-language library that implements a small, fast, self-contained, high-reliability, full-featured, public-domain SQL database engine.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 09:10 PM EST.*
