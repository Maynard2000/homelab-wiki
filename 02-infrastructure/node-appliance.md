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
| System / Shell | `bash`, `sudo`, `acpid`, `syslog` |
| Storage / FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security / Crypto | `openssl` |
| Dev / Ops | `git`, `curl` |

### Sudoers Configuration

The playbook enforces two sudo-related tasks:

1. **`/etc/sudoers` include directive** — ensures the line `#includedir /etc/sudoers.d` is present, validated with `visudo -cf`.
2. **`/etc/sudoers.d/wheel`** — grants passwordless sudo to user `maynard` and the `wheel` group, with `!requiretty` to allow non-interactive sessions.

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via `ansible.builtin.service` with OpenRC semantics. The following services are enabled and started at boot:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event daemon (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook targeting `hosts: appliance` with `become: true`. The playbook performs three categories of work:

1. **Package installation** — installs all baseline packages via `community.general.apk` with cache update.
2. **Sudoers hardening** — configures passwordless sudo for operational convenience.
3. **Service enablement** — starts and enables core OpenRC services.

### Service Bringup

Per the Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies:

1. Select `appliance` based on service requirements (low resource, always-on).
2. Create the service directory on the node (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not `systemd` units).

> **Note:** Because this node uses OpenRC, any new service must provide an OpenRC init script rather than a `systemd` unit file. The standard `deploy_mapper.yml` pattern (which writes `/etc/systemd/system/` units) does **not** apply here.

### Port & Service Registration

Currently, no services are registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated for DNS/DHCP, the following default ports are expected:

| Service | Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |

These should be registered in `profile_infra.yaml` under `appliance.services.defined` when brought online.

### Drift Status

The node reports **no drift**: defined, detected, and future states are all consistent (`active`). The `seaweedfs-volume` future role is planned but not yet reflected in detected state, which is expected and excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) into IP addresses. |
| **Drift** | A mismatch between the *defined* (intended) state and the *detected* (actual) state of a node. Zero drift means the node matches its declared configuration. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.lan`). |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This cluster uses `systemd` on most nodes but `OpenRC` on `appliance`. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. Manages services via `/etc/init.d/` scripts rather than `systemd` unit files. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **Sudoers** | The configuration file(s) that control which users can run commands as superuser (root). Managed in `/etc/sudoers` and `/etc/sudoers.d/`. |
| **SeaweedFS** | A distributed file system designed for storing large amounts of small files. The `appliance` node has a planned future role as a SeaweedFS volume server. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 07:46 AM EST.*
