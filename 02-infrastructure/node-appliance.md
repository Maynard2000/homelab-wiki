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
| Networking | `dnsmasq`, `iptables`, `openssh`, `openssh-client`, `openssl` |
| Disk & FS | `dosfstools`, `e2fsprogs` |
| Dev & Runtime | `bash`, `curl`, `git`, `python3`, `py3-pip`, `py3-virtualenv` |
| Admin | `sudo` |

### User & Privilege Setup

The playbook configures a dedicated user account `maynard` with passwordless sudo access. It ensures `/etc/sudoers` includes the `/etc/sudoers.d` drop-in directory and writes a dedicated file at `/etc/sudoers.d/wheel` granting both `maynard` and the `wheel` group full NOPASSWD sudo. The `!requiretty` default is set to allow sudo from non-interactive sessions (e.g., Ansible, scripts).

### OpenRC Services

Because the node uses OpenRC instead of `systemd`, service management is handled through the `ansible.builtin.service` module, which maps to OpenRC's `rc-service` and `rc-update` commands under the hood. The playbook enables and starts three essential services:

| Service | Purpose |
|---|---|
| `sshd` | Remote SSH access |
| `acpid` | ACPI event handling (power events) |
| `syslog` | System logging daemon |

---

## Deployment & Wiring

### Ansible Playbook

The node is provisioned via the `appliance.yml` playbook, which targets `hosts: appliance` with `become: true` for root-level operations. The playbook is idempotent—each task uses `state: present` or `state: started` to ensure repeatable runs without side effects.

### Service Bringup

Per the homelab Service Bringup SOP, the `appliance` node is listed as a valid target for new service deployments. The standard procedure applies:

1. **Select node** based on service requirements (CPU, RAM, port availability).
2. **Prepare directory** on the node (e.g., `/opt/<service>`).
3. **Deploy service files** and configure the init system.

**Important:** Because `appliance` runs OpenRC, any new service deployed here must use an OpenRC init script (placed in `/etc/init.d/` and enabled via `rc-update add <service> default`) rather than a `systemd` unit file. The standard `deploy_mapper.yml` playbook pattern—which writes `.service` files to `/etc/systemd/system/` and uses `ansible.builtin.systemd`—does **not** apply to this node. Adapt accordingly.

### Port & Network Considerations

No services are currently registered in the node's profile with defined ports. When deploying `dnsmasq` or `iptables` rules, ensure:

- **Port 53** (DNS) and **port 67/68** (DHCP) are free if enabling `dnsmasq`.
- Firewall rules via `iptables` persist across reboots (consider saving rules with `iptables-save` or using an OpenRC init script to restore them).

### Drift Monitoring

The node's status in the profile shows `drift: none`, meaning the detected state matches the defined state. The `profile_infra.yaml` schema tracks three states—`defined` (operator intent), `detected` (machine reality), and `future` (planned work)—and drift is calculated by comparing `defined` vs. `detected`.

---

## Learning Corner: Acronyms (TLAs) & Key Concepts

| Term | Definition |
|---|---|
| **ACPI** | Advanced Configuration and Power Interface. A standard for power management; `acpid` is the daemon that listens for hardware power events (e.g., power button press, lid close). |
| **Alpine Linux** | A security-oriented, lightweight Linux distribution based on musl libc and BusyBox. Commonly used in containers and minimal-footprint appliances. |
| **Ansible** | An open-source automation tool that uses YAML playbooks to configure and manage systems over SSH. |
| **DHCP** | Dynamic Host Configuration Protocol. Automatically assigns IP addresses to devices on a network. |
| **DNS** | Domain Name System. Translates domain names (e.g., `wiki.home`) to IP addresses. |
| **dnsmasq** | A lightweight, combined DNS forwarder and DHCP server. Ideal for small networks and homelab use. |
| **drift** | In the homelab profile schema, the difference between the `defined` state (what the operator intends) and the `detected` state (what the machine actually reports). `none` means they match. |
| **FQDN** | Fully Qualified Domain Name. The complete domain name for a host, including the domain suffix (e.g., `appliance.homelab.local`). |
| **init** | The first process started at boot (PID 1). Determines how services are managed. This node uses OpenRC; most others use systemd. |
| **iptables** | A user-space program to configure the Linux kernel's packet filtering rules (firewall). |
| **NOPASSWD** | A sudoers directive allowing a user to run sudo commands without entering a password. |
| **OpenRC** | A dependency-based init system used by Alpine Linux and others. An alternative to systemd, managed via `rc-service` and `rc-update`. |
| **SeaweedFS** | A distributed file system designed for handling large amounts of small files. The `appliance` node has a planned future role as a `seaweedfs-volume` node. |
| **sudoers** | The configuration file (`/etc/sudoers`) that defines which users can run which commands as which users, typically as root. |
| **systemd** | The init system and service manager used by most modern Linux distributions. Manages services via unit files (`.service`). Not used on this node. |

---
*Curated by Raphael from Git + RAG on 2026-12-16 11:52 AM EST.*
