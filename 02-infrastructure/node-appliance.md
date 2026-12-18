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
| Storage & FS | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### Sudo & Access Control

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures that `/etc/sudoers` includes the `#includedir /etc/sudoers.d` directive so that drop-in files are honored. Both operations are validated with `visudo -cf` to prevent syntax errors from locking out access.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which abstracts the init system. The playbook enables and starts three essential services:

- **`sshd`** — remote SSH access for administration
- **`acpid`** — ACPI event daemon for power-button and lid events
- **`syslog`** — system logging daemon

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets the `appliance` host group with `become: true` for root-level access. The playbook is idempotent—running it repeatedly will not duplicate packages or sudoers entries.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is a valid node selection when deploying new services that require minimal resources. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other nodes).

### Port & Service Registration

No services are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` or `iptables` rules are formalized as managed services, they should be added to the node YAML under `services.defined` with their port, unit name, and desired state.

### Drift Monitoring

The node's status is tracked across three dimensions in the profile:

| Dimension | Value |
|---|---|
| Defined (intent) | active |
| Detected (reality) | active |
| Drift | none |

This clean state confirms that the live machine matches the operator-authored intent with no configuration drift.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep, shutdown, and lid close. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (similar to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A mismatch between the operator-defined desired state and the actual observed state of a machine. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **IaC** | Infrastructure as Code — managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions, as opposed to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable set of steps for performing a routine operation. |
| **SSH** | Secure Shell — a cryptographic protocol for securely accessing and managing remote machines. |
| **Sudo** | Superuser Do — allows permitted users to run commands with elevated (root) privileges. |
| **Syslog** | The system logging facility that collects and stores log messages from the OS and applications. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 12:04 AM EST.*
