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

The playbook enforces passwordless sudo for the `maynard` user and the `wheel` group by writing a dedicated file to `/etc/sudoers.d/wheel`. It also ensures the main `/etc/sudoers` file includes the `#includedir /etc/sudoers.d` directive, validated with `visudo -cf`. This grants the operator full root access without interactive password prompts—essential for automated Ansible runs on a headless node.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module (which abstracts the init system). The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers include** — ensures `/etc/sudoers` references the drop-in directory.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo rules.
4. **Service enablement** — starts and enables `sshd`, `acpid`, and `syslog` via OpenRC.

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from the central inventory file at `~/homelab-iac/inventory.json` using variable interpolation (`${INVENTORY.appliance.*}`). The node is marked `registered: true`, meaning it is actively managed and discoverable by the cluster tooling.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection when deploying new services. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since `appliance` uses OpenRC rather than `systemd`, any new service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/` and managed with `rc-service` / `rc-update`) rather than `systemd` unit files deployed to `/etc/systemd/system/`.

### Ports & Network Role

No service ports are currently registered in the node profile. The installed `dnsmasq` package will bind to standard DNS ports (53/UDP, 53/TCP) and DHCP port (67/UDP) when activated. The `iptables` package provides kernel-level packet filtering without binding any ports itself.

### Drift Status

The node reports **zero drift**—defined state matches detected state exactly. All roles, services, and status fields are in alignment. The only forward-looking item is the planned `seaweedfs-volume` role, which is classified as `future` and excluded from drift calculations.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (analogous to `apt` or `dnf`). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain. |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. |
| **SOP** | Standard Operating Procedure — a documented set of step-by-step instructions for routine operations. |
| **Sudo** | Superuser Do — allows permitted users to execute commands as another user (typically root). |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of a phrase (e.g., DNS, DHCP). |
| **Drift** | Configuration drift — a mismatch between the defined (intended) state and the detected (actual) state of a node. |
| **Diskless** | A node that boots and runs primarily from RAM or network resources without relying on a local persistent disk. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, planned as a future role for this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-19 04:57 AM EST.*
