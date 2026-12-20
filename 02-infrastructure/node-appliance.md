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
| Disk/FS tools | `dosfstools`, `e2fsprogs` |
| Python tooling | `python3`, `py3-pip`, `py3-virtualenv` |
| Security | `openssl`, `sudo` |
| Utilities | `bash`, `curl`, `git` |

### User & Privilege Configuration

The playbook configures the `maynard` user with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full `NOPASSWD` sudo rights. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible tasks over SSH without a TTY).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled via the `ansible.builtin.service` module, which abstracts the underlying init system. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned by the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level access. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup

Per the cluster's Service Bringup SOP, the `appliance` node is a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on resource requirements (suitable for lightweight, always-on services).
2. **Prepare directory** at `/opt/<service>` on the node.
3. **Deploy service files** and configure OpenRC init scripts (not systemd units, which are used on other cluster nodes).
4. **Verify port availability** before binding any new service to a port.

### Key Considerations

- **No systemd units.** Any service deployed to `appliance` must use OpenRC `.conf` init scripts or be containerized. The `deploy_mapper.yml` playbook pattern (which writes `/etc/systemd/system/` unit files) does **not** apply here.
- **Diskless operation.** The node is designed to run without persistent local storage beyond the base OS image. Any service requiring stateful storage should target a future role assignment (e.g., `seaweedfs-volume`) or an external mount.
- **Drift monitoring.** The profile currently shows `drift: none`, meaning the live node state matches the defined intent in `profile_infra.yaml`. Any manual changes will be flagged on the next discovery cycle.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard that allows the OS to manage power events (sleep, shutdown on button press). |
| **APK** | Alpine Package Keeper. The package manager for Alpine Linux, analogous to `apt` on Debian or `dnf` on Fedora. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates human-readable domain names (e.g., `pihole.local`) into IP addresses. |
| **Drift** | The difference between a node's defined (intended) configuration and its detected (actual) state. Zero drift means the node matches its declared profile. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **IaC** | Infrastructure as Code. The practice of managing and provisioning infrastructure through machine-readable definition files rather than manual processes. |
| **Init** | Initialization system. The first process started at boot that manages all other services. This cluster uses `systemd` on most nodes and `OpenRC` on `appliance`. |
| **iptables** | A user-space program to configure the Linux kernel packet filtering ruleset (firewall). |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to `systemd`, lighter weight and simpler. |
| **SOP** | Standard Operating Procedure. A documented, repeatable process for completing a task—in this case, bringing up new services. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files, often used for object storage in homelab clusters. |
| **TTY** | Teletype (terminal). `!requiretty` in sudoers allows sudo commands to run without an attached terminal, needed for automated/SSH sessions. |
| **Wheel** | A traditional Unix group name for administrative users. On this node, members of `wheel` receive passwordless sudo. |

---
*Curated by Raphael from Git + RAG on 2026-12-20 06:59 AM EST.*
