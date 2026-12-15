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
| System / Shell | `bash`, `sudo`, `git`, `curl`, `openssl` |
| Disk / FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### Privilege & User Configuration

The playbook configures passwordless sudo for the `maynard` user and the `wheel` group. It also ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` with the following rules:

- `maynard` can run any command as any user without a password.
- All members of `wheel` receive the same privilege.
- `requiretty` is disabled for `maynard`, allowing non-interactive sudo usage (important for Ansible and scripted automation).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

These are the minimum services required for a manageable, observable node. No application-level services (e.g., `dnsmasq`, `iptables`) are enabled by default in the playbook—they are installed but must be explicitly configured and started when needed.

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook performs four tasks in sequence:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers directory inclusion** — ensures `/etc/sudoers` references `/etc/sudoers.d`.
3. **Sudoers drop-in** — writes `/etc/sudoers.d/wheel` with passwordless sudo rules, validated with `visudo -cf`.
4. **OpenRC service enablement** — enables and starts `sshd`, `acpid`, and `syslog`.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create the service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure the service.

**Important:** Because this node runs OpenRC, service unit files must be written as OpenRC init scripts (placed in `/etc/init.d/` and managed with `rc-update` / `rc-service`), not as `systemd` unit files. The `deploy_mapper.yml` playbook's `systemd`-based service installation pattern does **not** apply to this node.

### Ports & Network

No service ports are currently registered in the node's profile. When `dnsmasq` is activated, it will bind to standard DNS ports (53/UDP, 53/TCP). Port availability should be verified before enabling any new service, per the SOP pre-flight checklist.

### Drift Status

The node reports zero drift: defined, detected, and future states all align. The `diskless-alpine-node` role is both defined and detected, confirming the node is operating as intended.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses or lid closures. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `example.com`) into IP addresses. |
| **Drift** | A mismatch between the defined (intended) configuration and the detected (actual) state of a node. Zero drift means the node matches its declared profile. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services via `rc-service` and `rc-update` commands, unlike `systemd` which uses `systemctl`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for performing a task consistently. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that controls which users can run commands as other users, typically root. Drop-in files in `/etc/sudoers.d/` modularize these rules. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future planned role as a `seaweedfs-volume` server. |
| **TLA** | Three-Letter Acronym — an abbreviation formed from the initial letters of each word in a term (e.g., DNS, DHCP). |

---
*Curated by Raphael from Git + RAG on 2026-12-15 08:22 AM EST.*
