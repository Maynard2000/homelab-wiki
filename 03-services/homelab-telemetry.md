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
dashboard:
  title: Homelab Telemetry
  panels:
    - title: CPU Usage
      type: graph
      targets:
        - metric: cpu.usage
    - title: Memory Usage
      type: graph
      targets:
        - metric: memory.usage
```

## Deployment/Wiring (Ports, systemd, Playbooks)

### Ports

- **Telemetry Daemon**: 5000
- **SQLite Collector API**: 8000
- **Grafana Dashboard**: 3000

### systemd Services

#### Telemetry Daemon

```ini
# /etc/systemd/system/homelab-telemetry.service
[Unit]
Description=Homelab Telemetry Daemon
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-daemon.py /etc/homelab-telemetry/config.yaml
Restart=always

[Install]
WantedBy=multi-user.target
```

#### SQLite Collector API

```ini
# /etc/systemd/system/homelab-telemetry-api.service
[Unit]
Description=Homelab Telemetry API
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/python3 /usr/local/bin/homelab-telemetry-api.py /etc/homelab-telemetry/api.yaml
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Grafana Dashboard

```ini
# /etc/systemd/system/homelab-telemetry-grafana.service
[Unit]
Description=Homelab Telemetry Grafana
After=network.target

[Service]
User=homelab
Group=homelab
ExecStart=/usr/bin/grafana-server --config=/etc/grafana/grafana.ini
Restart=always

[Install]
WantedBy=multi-user.target
```

### Playbooks

#### Deploy Playbook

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
          - grafana
        state: present

    - name: Copy configuration files
      copy:
        src: /path/to/config.yaml
        dest: /etc/homelab-telemetry/config.yaml
      notify: Restart Telemetry Daemon

    - name: Copy API configuration files
      copy:
        src: /path/to/api.yaml
        dest: /etc/homelab-telemetry/api.yaml
      notify: Restart SQLite Collector API

    - name: Copy Grafana configuration files
      copy:
        src: /path/to/grafana.yaml
        dest: /etc/homelab-telemetry/grafana.yaml
      notify: Restart Grafana Dashboard

  handlers:
    - name: Restart Telemetry Daemon
      systemd:
        name: homelab-telemetry
        state: restarted

    - name: Restart SQLite Collector API
      systemd:
        name: homelab-telemetry-api
        state: restarted

    - name: Restart Grafana Dashboard
      systemd:
        name: homelab-telemetry-grafana
        state: restarted
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **Grafana**: An open-source platform for monitoring and observability, providing tools for data visualization and alerting.
- **SQLite**: A C-language library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 02:52 PM EST.*
