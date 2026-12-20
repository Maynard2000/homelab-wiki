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
| System | `bash`, `acpid`, `syslog`, `sudo` |
| Storage/Disk | `dosfstools`, `e2fsprogs` |
| Dev/Python | `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access via `/etc/sudoers.d/wheel`. The sudoers drop-in grants full NOPASSWD privileges to both the `maynard` user and the `wheel` group, with `!requiretty` set to allow non-interactive sudo usage. The main `/etc/sudoers` file is also ensured to include the `/etc/sudoers.d` directory.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs three core tasks:

1. **Package installation** — Uses `community.general.apk` with `update_cache: true` to ensure all baseline packages are present.
2. **Sudoers configuration** — Ensures `/etc/sudoers.d` is included and deploys the `wheel` drop-in file with validated syntax (`visudo -cf`).
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each via OpenRC.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy secrets, and configure the service. However, since `appliance` runs OpenRC, any new service unit files must use OpenRC init scripts rather than `systemd` unit files. This is a critical distinction—do not deploy `systemd` `.service` files to this node.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` service (installed but not yet registered) would typically bind to port `53` (DNS) and potentially `67` (DHCP). The `iptables` package provides packet filtering capabilities without binding ports. Any future service registration should be documented in the node's `services.defined` list within the profile YAML.

### Drift Status

The node reports **zero drift**—defined, detected, and future states are all aligned. The role `diskless-alpine-node` is both defined and detected, confirming the node is operating as intended. The `seaweedfs-volume` role remains in the future state and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. `acpid` listens for ACPI events like power button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and busybox. Commonly used in containers and minimal deployments. |
| **Ansible** | An automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **dnsmasq** | A lightweight DNS forwarder and DHCP server, often used in small networks and homelabs. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. Zero drift means the node matches its configuration. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others, as an alternative to `systemd`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **sudoers** | The configuration file(s) that control which users can run which commands as superuser. |
| **systemd** | The dominant init system and service manager on most modern Linux distributions. Uses `.service` unit files. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 11:05 PM EST.*
