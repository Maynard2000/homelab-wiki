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
| Runtime & Dev | `python3`, `py3-pip`, `py3-virtualenv`, `git` |
| Security | `openssl`, `sudo` |
| Shell & Utils | `bash`, `curl` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` directory and deploys a drop-in file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo privileges. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, cron).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management follows the `ansible.builtin.service` module with OpenRC semantics. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook targeting `hosts: appliance` with `become: true` for root escalation. The playbook executes in a linear sequence:

1. **Package installation** — `community.general.apk` installs all baseline packages with cache update.
2. **Sudoers hardening** — `lineinfile` ensures the include directive exists; `copy` deploys the wheel sudoers drop-in with validation via `visudo -cf`.
3. **Service enablement** — `ansible.builtin.service` loops over `sshd`, `acpid`, and `syslog` to enable and start each.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is a valid target for new service deployment. The standard procedure applies:

1. Select `appliance` from the inventory based on service requirements.
2. Create a service directory (e.g., `/opt/<service>`).
3. Deploy service files and configure OpenRC init scripts (not systemd units, unlike other cluster nodes).
4. Enable and start the service via OpenRC.

### Ports

No services are currently registered with defined ports in the node profile. The `dnsmasq` service, when activated, would typically bind to port **53** (DNS) and optionally **67** (DHCP). Port availability should be verified before enabling any new listeners, per the SOP pre-flight checklist.

### Drift & State

The node reports `drift: none`—its defined state matches detected reality. The `services.defined` list is empty, meaning no application-level services have been formally registered in the profile yet. Any future service additions should be reflected in both the Ansible playbooks and the `profile_infra.yaml` node definition.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface — a standard for power management and hardware event reporting. `acpid` is the daemon that listens for ACPI events like power button presses. |
| **APK** | Alpine Package Keeper — the package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol — automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System — translates human-readable domain names (e.g., `wiki.home`) into IP addresses. |
| **Drift** | A state where a node's actual configuration diverges from its defined/intended configuration. `drift: none` means they match. |
| **FQDN** | Fully Qualified Domain Name — the complete domain name of a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **Init system** | The first process (PID 1) that starts on boot and manages other services. This node uses OpenRC; most others use systemd. |
| **NOPASSWD** | A sudoers directive allowing a user to run privileged commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and other lightweight distributions. It manages services via `/etc/init.d/` scripts. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` storage node. |
| **SOP** | Standard Operating Procedure — a documented, repeatable process for completing a task consistently. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which user, typically as root. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages services via unit files (`.service`). |

---
*Curated by Raphael from Git + RAG on 2026-12-17 11:08 PM EST.*
