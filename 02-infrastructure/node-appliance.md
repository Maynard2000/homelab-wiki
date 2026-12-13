# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine serving as a minimal-utility node in the homelab cluster. Its defined role is **diskless-alpine-node**, meaning it runs a stripped-down operating system with a small footprint, relying on network access and remote management rather than local storage or heavy workloads.

This node is architecturally distinct from the cluster's AI/ML workers (`agx-orin`, `maynard-Z170N-Gaming-5`) and general-purpose hosts. It carries no GPU, runs no inference models, and hosts no registered services at present. Instead, it functions as a lean, always-available utility box — suitable for lightweight tasks like DNS/DHCP (via `dnsmasq`), firewall rules (via `iptables`), or future distributed storage roles.

A **future role** of `seaweedfs-volume` is planned, which would repurpose the node as a distributed storage volume server using SeaweedFS. This has not yet been deployed.

The node uses **OpenRC** as its init system (consistent with Alpine Linux), not systemd. This is a key architectural difference from most other nodes in the cluster and affects how services are managed.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Role (defined) | diskless-alpine-node |
| Role (future) | seaweedfs-volume |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook installs the following baseline packages via `apk`:

| Category | Packages |
|---|---|
| Shell & tools | `bash`, `curl`, `git` |
| Networking | `dnsmasq`, `iptables` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Security | `openssl`, `openssh`, `openssh-client` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |
| Privileges | `sudo` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers`** — ensures the line `#includedir /etc/sudoers.d` is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group:

```
Defaults:maynard !requiretty
maynard ALL=(ALL:ALL) NOPASSWD: ALL
%wheel ALL=(ALL:ALL) NOPASSWD: ALL
```

This mirrors the cluster-wide convention of allowing the `maynard` user unrestricted sudo access for automation and remote management.

### OpenRC Services

The playbook enables and starts three essential OpenRC services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling |
| `syslog` | System logging |

These are managed via the `ansible.builtin.service` module, which on Alpine maps to OpenRC's `rc-service` and `rc-update` commands under the hood.

---

## Deployment & Wiring

### Ansible Playbook

The node is configured by the playbook `appliance.yml` in the `homelab-iac` repository:

```yaml
- name: Configure lightweight Alpine appliance node
  hosts: appliance
  become: true
```

**Key deployment characteristics:**

- **No systemd units.** Unlike other cluster nodes (e.g., `agx-orin` which deploys `qdrant.service`, `raphael-rag.service`, `llama-server.service` via systemd), `appliance` uses OpenRC service management exclusively.
- **No registered service ports.** The node YAML confirms `services.defined: []` and `services.detected: []` — no ports are currently bound or exposed.
- **No Docker.** The node's Docker capability is tracked in inventory but no containers are deployed.
- **No loaded models.** `loaded_models: []` — this node runs no AI/ML workloads.

### Service Bringup

Per the **Service Bringup SOP**, `appliance` is listed as a valid node selection when provisioning new services. The standard procedure applies:

1. Select `appliance` as the target node.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units).
4. Enable and start the service via OpenRC.

### Drift Status

The node reports **zero drift** — defined, detected, and future states are all `active` with matching roles. The node is in a clean, expected state with no configuration divergence.

### Network Access

The node is reachable via SSH on the port defined in `${INVENTORY.appliance.ssh_port}`. Its FQDN and IP are resolved from the inventory. No additional firewall rules or port forwards are currently configured beyond baseline SSH access.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. The `acpid` daemon listens for ACPI events (e.g., power button presses). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal deployments. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **apk** | Alpine Package Keeper — the package manager for Alpine Linux, equivalent to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) to IP addresses. `dnsmasq` provides lightweight DNS/DHCP. |
| **drift** | In this homelab's state model, drift measures the difference between *defined* (intended) and *detected* (actual) configuration. Zero drift means the node matches its declared state. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other Gentoo-derived distributions. An alternative to systemd. |
| **SeaweedFS** | An open-source distributed storage system designed for large-scale file storage with S3 compatibility. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **sudoers** | The configuration file(s) that control which users can run commands as superuser (root) and how. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Not used on this node (OpenRC instead). |
| **TLD** | Top-Level Domain — the last segment of a domain name (e.g., `.com`, `.local`). In this context, "TLA" in the section title refers to Three-Letter Acronyms. |

---
*Curated by Raphael (`agx-orin`) from Git + RAG on 2026-12-12 08:19 PM EST.*
