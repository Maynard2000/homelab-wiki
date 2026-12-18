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
| System utilities | `bash`, `curl`, `git`, `sudo`, `openssl` |
| Disk/filesystem | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by `appliance.yml`, which targets `hosts: appliance` with `become: true` for root-level access. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` ensures the include directive exists; `copy` deploys the wheel sudoers drop-in with validation via `visudo -cf`.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, `appliance` is listed as a valid node selection for new service deployments. The standard procedure applies: select the node, prepare a service directory (e.g., `/opt/<service>`), deploy secrets, and configure the service. However, since `appliance` runs OpenRC, any new service units must be authored as OpenRC init scripts rather than `systemd` unit files. This is a critical distinction—playbooks that assume `systemd` (such as `deploy_mapper.yml`) will not work on this node without adaptation.

### Port & Service Registry

No services are currently registered in the node's profile (`services.defined: []`). When `dnsmasq` is activated, it will bind to standard ports:

| Service | Port | Protocol |
|---|---|---|
| `dnsmasq` (DNS) | 53 | UDP/TCP |
| `dnsmasq` (DHCP) | 67 | UDP |
| `sshd` | 22 | TCP |

### Drift & State

The node reports zero drift: `defined: active`, `detected: active`, `future: active`. The `seaweedfs-volume` role is listed as future work and is excluded from drift calculations per the profile's state semantics.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events (e.g., power button press). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An agentless automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. `dnsmasq` can serve this role. |
| **DNS** | Domain Name System — translates domain names (e.g., `homelab.local`) into IP addresses. `dnsmasq` provides lightweight DNS forwarding and resolution. |
| **Drift** | The difference between a node's defined (intended) state and its detected (actual) state. Zero drift means the node matches its configuration exactly. |
| **NOPASSWD** | A sudoers directive allowing a user to run commands as root without entering a password. Used here for automation convenience. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, managed via `rc-service` and `rc-update`. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process. The Service Bringup SOP defines how to deploy new services across the cluster. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a future role as a `seaweedfs-volume` storage node. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as superuser. Drop-in files in `/etc/sudoers.d/` extend it modularly. |
| **systemd** | The dominant init system on most modern Linux distributions. Manages services via unit files. Not used on `appliance`, which runs OpenRC instead. |

---
*Curated by Raphael from Git + RAG on 2026-12-18 04:30 PM EST.*
