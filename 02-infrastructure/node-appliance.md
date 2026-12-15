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
| Network services | `dnsmasq`, `iptables` |
| Shell & utilities | `bash`, `curl`, `git`, `sudo` |
| Disk & filesystem | `dosfstools`, `e2fsprogs` |
| Security & crypto | `openssl`, `openssh`, `openssh-client` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures that `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting full NOPASSWD sudo to both `maynard` and the `wheel` group. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access for management |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update enabled.
2. **Sudoers hardening** — `ansible.builtin.lineinfile` ensures the include directive exists; `ansible.builtin.copy` writes the wheel sudoers file with `visudo -cf` validation.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy service files, and configure the init system. On this node, any new service must use **OpenRC init scripts** rather than `systemd` unit files. This is a critical distinction—playbooks and runbooks written for `systemd`-based nodes (like `deploy_mapper.yml`, which writes to `/etc/systemd/system/`) will not work here without adaptation.

### Ports & Network

No services are currently registered with defined ports in the node profile. The `dnsmasq` package is installed and available for DNS/DHCP duties (typically ports 53/UDP and 67/UDP), but it is not yet enabled or configured via the playbook. Similarly, `iptables` rules are not codified in the current automation. When these services are brought online, port availability should be verified per the SOP pre-flight checklist.

### Drift Status

The node reports **zero drift**: defined, detected, and future states are all aligned. The defined role `diskless-alpine-node` matches the detected role, and no unplanned services or configuration changes have been observed. The future role `seaweedfs-volume` is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event handling. The `acpid` daemon listens for events like power button presses. |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) to IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | A divergence between the *defined* (intended) configuration and the *detected* (actual) state of a node. Zero drift means the node matches its declared profile exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. It manages services via `rc-service` (start/stop) and `rc-update` (enable/disable at boot), unlike `systemd`'s `systemctl`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` server. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The homelab maintains a Service Bringup SOP for consistent deployment across nodes. |
| **Sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend it modularly. |
| **Systemd** | The init system and service manager used by most modern Linux distributions. It uses unit files (`.service`) and `systemctl` for management. The `appliance` node does *not* use systemd. |

---
*Curated by Raphael from Git + RAG on 2026-12-14 08:59 PM EST.*
