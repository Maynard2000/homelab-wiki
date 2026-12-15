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

| Function | Packages |
|---|---|
| Networking & security | `dnsmasq`, `iptables`, `openssh`, `openssl` |
| Shell & tooling | `bash`, `curl`, `git`, `sudo` |
| Python runtime | `python3`, `py3-pip`, `py3-virtualenv` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |

### Privilege & Access Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` and `%wheel` members receive `NOPASSWD: ALL` sudo access.
- `requiretty` is disabled for `maynard`, allowing sudo from non-interactive sessions (e.g., Ansible, SSH scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache refresh.
2. **Sudoers setup** — Ensures the include directive exists, then writes the privilege file.
3. **Service enablement** — Loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are sourced from the central inventory file at `~/homelab-iac/inventory.json` via variable interpolation (`${INVENTORY.appliance.*}`). The hardware specs (model, RAM, OS, init system, Docker availability) are similarly templated from inventory variables, keeping the profile declarative and environment-agnostic.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), and deploy. However, since no services are currently defined in the node's profile, any future deployment would require updating both the `appliance.yml` playbook and the `profile_infra.yaml` node entry to register the new service, port, and unit file.

### Drift Monitoring

The node's status tracking shows `defined: active`, `detected: active`, and `drift: none`, confirming that the live state matches the declared intent. The `seaweedfs-volume` future role is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard that lets the OS manage power events like sleep buttons and thermal alerts. |
| **APK** | Alpine Package Keeper — the package manager used by Alpine Linux (similar to `apt` on Debian or `dnf` on Fedora). |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `example.com`) into IP addresses. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **OpenRC** | A dependency-based init system used by Alpine Linux as an alternative to `systemd`. Manages services via `rc-service` and `rc-update` commands. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **SSH** | Secure Shell — a protocol for encrypted remote terminal access to a machine. |
| **systemd** | The default init system and service manager on most modern Linux distributions; manages boot process and service lifecycle. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |
| **drift** | In infrastructure management, the difference between the declared/desired configuration and the actual running state of a system. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 04:09 AM EST.*
