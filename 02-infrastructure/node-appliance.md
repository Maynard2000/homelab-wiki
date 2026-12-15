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
| Disk & FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory, then writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Unlike the `systemd`-based nodes, `appliance` manages services through OpenRC. The playbook enables and starts three core services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers configuration** — `lineinfile` ensures the include directive exists; `copy` writes the wheel sudoers drop-in.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. When bringing up a service here, note that OpenRC replaces `systemd` unit files. Service units must be placed in `/etc/init.d/` and managed with `rc-service` and `rc-update` rather than `systemctl`. The standard SOP steps still apply: select the node, prepare a directory under `/opt/<service>`, deploy secrets, and configure the service.

### Inventory & Endpoint

The node's endpoint details (IP address, SSH port, FQDN) are resolved from `inventory.json` via variable interpolation (`${INVENTORY.appliance.*}`). The node is registered (`registered: true`) and reachable, with detected state matching defined state—no drift.

### Future: SeaweedFS Volume

The `future` role designation `seaweedfs-volume` indicates a planned expansion into distributed object storage. When activated, this will require additional packages, a SeaweedFS volume server configuration, and an OpenRC init script. No services, ports, or units are defined for this role yet.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `wiki.home`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name for a host, including the top-level domain (e.g., `appliance.homelab.local`). |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages services via scripts in `/etc/init.d/` and the `rc-service` / `rc-update` commands, as opposed to `systemd`'s unit files and `systemctl`. |
| **SeaweedFS** | A distributed file system optimized for small files, often used for object storage in homelab clusters. Planned as a future role for this node. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The Service Bringup SOP defines how new services are deployed across the cluster. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend this configuration modularly. |

---
*Curated by Raphael from Git + RAG on 2026-12-15 01:05 PM EST.*
