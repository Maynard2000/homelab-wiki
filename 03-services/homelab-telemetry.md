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
  - name: frser-sqlite-datasource
    type: sqlite
    url: file:///var/lib/homelab-telemetry/telemetry.db
```

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Telemetry Daemon**: 8091 (HTTP)
- **Grafana Dashboard**: 3000 (HTTP)
- **Caddy Reverse Proxy**: 80 (HTTP), 443 (HTTPS)

### systemd Services

#### Telemetry Daemon

```ini
# /etc/systemd/system/telemetry.service
[Unit]
Description=Telemetry Daemon
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/telemetry.py --config /etc/homelab-telemetry/config.yaml
Restart=always

[Install]
WantedBy=multi-user.target
```

#### SQLite Collector API

```ini
# /etc/systemd/system/sqlite-api.service
[Unit]
Description=SQLite Collector API
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/sqlite-api.py --config /etc/homelab-telemetry/api.yaml
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Grafana Dashboard

```ini
# /etc/systemd/system/grafana.service
[Unit]
Description=Grafana Dashboard
After=network.target

[Service]
User=grafana
Group=grafana
ExecStart=/usr/sbin/grafana-server --config-file=/etc/grafana/grafana.ini
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

#### Ansible Playbook for Deployment

```yaml
# deploy.yml
---
- name: Deploy homelab-telemetry
  hosts: homelab
  become: yes
  tasks:
    - name: Install dependencies
      apt:
        name:
          - python3
          - python3-pip
          - sqlite3
          - grafana
        state: present

    - name: Copy configuration files
      copy:
        src: files/config.yaml
        dest: /etc/homelab-telemetry/config.yaml
      notify: Restart Telemetry Daemon

    - name: Copy SQLite API configuration
      copy:
        src: files/api.yaml
        dest: /etc/homelab-telemetry/api.yaml
      notify: Restart SQLite Collector API

    - name: Copy Grafana configuration
      copy:
        src: files/grafana.yaml
        dest: /etc/grafana/grafana.ini
      notify: Restart Grafana Dashboard

    - name: Install Python packages
      pip:
        name:
          - requests
          - flask
          - sqlite3
        state: present

    - name: Start and enable services
      systemd:
        name: "{{ item }}"
        state: started
        enabled: yes
      loop:
        - telemetry
        - sqlite-api
        - grafana

  handlers:
    - name: Restart Telemetry Daemon
      systemd:
        name: telemetry
        state: restarted

    - name: Restart SQLite Collector API
      systemd:
        name: sqlite-api
        state: restarted

    - name: Restart Grafana Dashboard
      systemd:
        name: grafana
        state: restarted
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **Caddy**: A web server with automatic HTTPS - A simple, efficient, and secure web server that supports automatic HTTPS.
- **Grafana**: An open-source platform for monitoring and observability - A tool for creating custom dashboards to visualize and analyze data.
- **HTTP**: Hypertext Transfer Protocol - A protocol for transferring data over the web.
- **SQLite**: A C-language library that implements a small, fast, self-contained, high-reliability, full-featured, SQL database engine - A lightweight database that stores data in a single file.
- **Telemetry**: The collection and analysis of data about the performance and behavior of a system - A process for monitoring and collecting data about a system's performance and behavior.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 08:33 PM EST.*
