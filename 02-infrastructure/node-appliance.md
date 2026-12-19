# Compute Node: appliance

## Purpose & Architecture

The `appliance` node is a lightweight, diskless Alpine Linux machine within the homelab cluster. It fulfills a focused operational niche: providing essential infrastructure services—specifically DNS/DHCP resolution via `dnsmasq` and packet filtering via `iptables`—while maintaining a minimal footprint. The node is intentionally designed to be always-on and resource-efficient, making it ideal for foundational network tasks that demand high availability without heavy compute overhead.

Architecturally, the node diverges from the rest of the cluster in two key ways. First, it runs **Alpine Linux**, a security-oriented, minimal distribution that reduces attack surface and resource consumption. Second, it uses **OpenRC** as its init system rather than `systemd`, which is standard on the other nodes. This distinction requires separate service management workflows and is reflected in the Ansible automation.

The node is currently registered and active with no configuration drift. Its defined role is `diskless-alpine-node`, and it has a planned future role as a `seaweedfs-volume` node for distributed storage. No services are currently registered in the profile, though `dnsmasq` and `iptables` are installed and available for use.

---

## Configuration & Components

### Node Profile

| Property | Value |
|---|---|
| Hostname | `appliance` |
| Defined role | `diskless-alpine-node` |
| Future role | `seaweedfs-volume` |
| OS | Alpine Linux |
| Init system | OpenRC |
| Status | active, no drift |
| Registered services | none |

### Installed Packages

The `appliance.yml` Ansible playbook provisions the node using `community.general.apk` to install a curated set of baseline packages. These packages are grouped by function below:

| Category | Packages |
|---|---|
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client` |
| Security | `openssl`, `sudo` |
| Filesystem | `dosfstools`, `e2fsprogs` |
| Dev tooling | `git`, `bash`, `curl` |
| Python | `python3`, `py3-pip`, `py3-virtualenv` |

### Sudoers Configuration

The playbook enforces two critical access-control tasks:

1. **Sudoers include directive** — Ensures `/etc/sudoers` contains the line `#includedir /etc/sudoers.d`, validated with `visudo -cf`.
2. **Passwordless sudo for `maynard` and `wheel`** — Writes `/etc/sudoers.d/wheel` (mode `0440`, owned by `root:root`) granting `NOPASSWD: ALL` to both the `maynard` user and the `wheel` group, with `!requiretty` set.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, a dedicated playbook targeting the `appliance` host with `become: true` (root escalation). The playbook runs as root and performs all package installation, sudoers configuration, and service enablement in a single pass.

```yaml
- name: Configure lightweight Alpine appliance node
  hosts: appliance
  become: true
```

### Key Differences from Other Nodes

| Aspect | `appliance` | Other nodes |
|---|---|---|
| Init system | OpenRC | `systemd` |
| Package mgr | `apk` | `apt`/`dnf` |
| Service module | `ansible.builtin.service` | `ansible.builtin.systemd` |
| Sudoers pattern | `/etc/sudoers.d/wheel` | varies |

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new services. The standard procedure applies:

1. **Select node** — `appliance` is chosen for lightweight infrastructure workloads.
2. **Prepare directory** — Create the service directory (e.g., `/opt/<service>`).
3. **Deploy service files** — For OpenRC, create an init script under `/etc/init.d/` and enable via `rc-update add <service> default`.
4. **Verify port availability** — Confirm required ports are not in use before binding.

### Ports

No services are currently registered in the node profile. The `dnsmasq` service, once enabled, would typically bind to:

| Port | Protocol | Service |
|---|---|---|
| 53 | UDP/TCP | DNS |
| 67 | UDP | DHCP |

These are standard `dnsmasq` defaults and are not yet formally declared in the profile's `services.defined` list.

### Future Plans

The node's `future` role is `seaweedfs-volume`, indicating a planned expansion into distributed object storage. When this role is activated, additional packages, ports, and OpenRC service definitions will be required and should be tracked in the profile YAML.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on `musl libc` and `busybox`. Known for its small footprint and minimal attack surface. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names into IP addresses. |
| **DNSMASQ** | A lightweight, combined DNS forwarder and DHCP server. Commonly used in small networks and homelabs. |
| **Drift** | In this homelab's context, the difference between the operator-defined intent (`defined`) and the machine-observed reality (`detected`). "No drift" means the node matches its declared configuration. |
| **IaC** | Infrastructure as Code — the practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **IPTables** | A user-space utility for configuring the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive that allows a user to run commands as root without being prompted for a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. An alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **Sudoers** | The configuration file(s) that control which users can run which commands as superuser via `sudo`. |
| **Syslog** | A system logging protocol and daemon. On Alpine, the `syslog` service collects and stores system messages. |
| **Visudo** | A tool for validating sudoers files before they are committed, preventing syntax errors that could lock out administrative access. |
| **Wheel group** | A Unix group traditionally granted administrative (sudo) privileges. Members can execute commands as root. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 03:32 PM EST.*
