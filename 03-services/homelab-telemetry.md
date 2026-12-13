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

## Deployment/Wiring

### Ports

- **Telemetry Daemon**: Exposes no ports directly.
- **SQLite Collector API**: Runs on port 5000.
- **Grafana Dashboard**: Runs on port 3000.

### systemd

The project includes systemd service files to manage the deployment and operation of the components.

#### Telemetry Daemon

```ini
# /etc/systemd/system/homelab-telemetry.service
[Unit]
Description=Homelab Telemetry Daemon
After=network.target

[Service]
ExecStart=/usr/bin/python3 /usr/local/bin/telemetry_daemon.py
Restart=always
User=homelab
Group=homelab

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
ExecStart=/usr/bin/python3 /usr/local/bin/api.py
Restart=always
User=homelab
Group=homelab

[Install]
WantedBy=multi-user.target
```

#### Grafana Dashboard

Grafana is typically installed and managed separately, but the project includes a systemd service file to manage the Grafana service.

```ini
# /etc/systemd/system/grafana.service
[Unit]
Description=Grafana instance
After=network.target

[Service]
User=grafana
Group=grafana
ExecStart=/usr/sbin/grafana-server --config=/etc/grafana/grafana.ini
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

### Playbooks

The project includes Ansible playbooks to automate the deployment and configuration of the components.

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
        state: present

    - name: Install homelab-telemetry
      pip:
        name:
          - homelab-telemetry
        state: present

    - name: Configure homelab-telemetry
      template:
        src: config.yaml.j2
        dest: /etc/homelab-telemetry/config.yaml

    - name: Start and enable homelab-telemetry service
      systemd:
        name: homelab-telemetry
        state: started
        enabled: yes
```

#### Grafana Playbook

```yaml
# deploy_grafana.yml
---
- name: Deploy Grafana
  hosts: homelab
  become: yes
  tasks:
    - name: Install Grafana
      apt:
        name: grafana
        state: present

    - name: Start and enable Grafana service
      systemd:
        name: grafana
        state: started
        enabled: yes
```

## Learning Corner: Acronyms (TLAs) & Key Concepts

- **API**: Application Programming Interface - A set of rules and protocols for building and interacting with software applications.
- **SQLite**: A C-language library that provides a lightweight disk-based database that doesn’t require a separate server process and allows accessing the database using a nonstandard variant of the SQL query language.
- **Grafana**: An open-source platform for monitoring and observability, designed to handle large volumes of data and provide real-time insights.
- **YAML**: YAML Ain't Markup Language - A human-readable data serialization standard for all programming languages.

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-13 04:55 PM EST.*
