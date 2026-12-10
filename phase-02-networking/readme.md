# Phase 2: Network Configuration & Host Resolution

## Executive Summary
This phase transitions the **Red Hat Enterprise Linux 9 (RHEL 9)** server from dynamic DHCP addressing to a deterministic, multi-homed static network configuration. Using native RH124 command-line tools (`nmcli`, `hostnamectl`, `ip`, `getent`, and `ss`), the host is configured with a persistent FQDN, dual isolated network interfaces (external management/service access and internal backup transport), local static host resolution, and a baseline listening socket audit.

---

## Network Architecture & Interface Matrix

### 1. Host Identity
* **Static Hostname (FQDN):** `rhel-server01.corp.local`
* **Short Alias:** `rhel-server01`
* **Platform:** VMware Virtual Machine (RHEL 9.2)

### 2. Interface & Routing Design
| Interface | NetworkManager Profile | Role | IPv4 Address / Prefix | Default Gateway | DNS | Routing Scope |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `ens160` | `static-ens160` | Primary External / Admin Access | `192.168.1.50/24` | `192.168.1.1` | `8.8.8.8` | Default route (`metric 100`) + local subnet |
| `ens224` | `internal-net` | Secondary Internal / Backup Network | `10.10.10.10/24` | *None* | *None* | Isolated link-local subnet (`metric 101`) |
| `lo` | `lo` | Loopback | `127.0.0.1/8` | *None* | *None* | Localhost IPC |

> **Routing Design Note:** Only the primary interface (`ens160`) carries a default gateway (`192.168.1.1`). Leaving `ipv4.gateway` unset on `ens224` prevents asymmetric routing or default-route conflicts while isolating internal backup traffic (`10.10.10.0/24`) for Phase 3.

---

## Implementation Steps & Commands

### Step 1: Persistent Hostname Configuration
```bash
# Set persistent static FQDN (updates /etc/hostname via systemd-hostnamed)
hostnamectl set-hostname rhel-server01.corp.local
```

### Step 2: Primary Static IPv4 Interface (`ens160`)
```bash
# Configure manual IPv4 addressing, gateway, DNS, and persistent autoconnect
nmcli con mod static-ens160 \
  ipv4.method manual \
  ipv4.addresses 192.168.1.50/24 \
  ipv4.gateway 192.168.1.1 \
  ipv4.dns 8.8.8.8 \
  connection.autoconnect yes

# Reload active profile
nmcli con up static-ens160
```

### Step 3: Secondary Internal Interface (`ens224`)
```bash
# Create isolated internal ethernet profile without a default gateway
nmcli con add type ethernet \
  con-name internal-net \
  ifname ens224 \
  ipv4.method manual \
  ipv4.addresses 10.10.10.10/24 \
  connection.autoconnect yes

# Activate secondary interface
nmcli con up internal-net
```

### Step 4: Local Static Host Resolution (`/etc/hosts`)
Stored in `./configs/hosts` and applied to `/etc/hosts`:
```text
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
192.168.1.50 rhel-server01.corp.local rhel-server01
10.10.10.20 backup-node.corp.local backup-node
```

---

## Verification & Validation Outputs

### 1. System Hostname Verification (`hostnamectl`)
```text
[root@rhel-server01 ~]# hostnamectl
 Static hostname: rhel-server01.corp.local
       Icon name: computer-vm
         Chassis: vm 🖴
      Machine ID: b3ef4285f32d4bf5ab38243ea634b4c6
         Boot ID: fe443128fa7742f2b20736576d1cc246
  Virtualization: vmware
Operating System: Red Hat Enterprise Linux 9.2 (Plow)     
     CPE OS Name: cpe:/o:redhat:enterprise_linux:9::baseos
          Kernel: Linux 5.14.0-284.11.1.el9_2.x86_64
    Architecture: x86-64
 Hardware Vendor: VMware, Inc.
  Hardware Model: VMware20,1
Firmware Version: VMW201.00V.25600138.B64.2607151225
```

### 2. NetworkManager Profiles & Interface Addressing (`nmcli` & `ip -br a`)
```text
[root@rhel-server01 ~]# nmcli con show
NAME           UUID                                  TYPE      DEVICE 
static-ens160  10be8967-10c7-4a98-a364-6d3dc1e3eedc  ethernet  ens160 
internal-net   1f00e8e2-e03a-4166-9b0d-0763ba119880  ethernet  ens224 
lo             a9a86538-d363-417c-a3e3-7830c3a08190  loopback  lo     

[root@rhel-server01 ~]# ip -br a
lo               UNKNOWN        127.0.0.1/8 ::1/128 
ens160           UP             192.168.1.50/24 fe80::df1b:c43f:3679:5640/64 
ens224           UP             10.10.10.10/24 fe80::f8da:91c8:6bf6:6d54/64 
```

### 3. IPv4 Routing Table Verification (`ip route`)
```text
[root@rhel-server01 ~]# ip route
default via 192.168.1.1 dev ens160 proto static metric 100 
10.10.10.0/24 dev ens224 proto kernel scope link src 10.10.10.10 metric 101 
192.168.1.0/24 dev ens160 proto kernel scope link src 192.168.1.50 metric 100 
```

### 4. Name Service Switch (NSS) Host Resolution (`getent`)
```text
[root@rhel-server01 ~]# getent hosts rhel-server01.corp.local backup-node.corp.local
fe80::df1b:c43f:3679:5640 rhel-server01.corp.local
fe80::f8da:91c8:6bf6:6d54 rhel-server01.corp.local
10.10.10.20     backup-node.corp.local backup-node
```
*(Note: `getent hosts` queries `AF_INET6` first, matching `systemd-resolved`/`myhostname` link-local addresses for the local machine's static hostname while resolving `backup-node.corp.local` directly from `/etc/hosts` to `10.10.10.20`.)*

### 5. Baseline Listening Socket Audit (`ss -tulnp`)
```text
[root@rhel-server01 ~]# ss -tulnp
Netid     State      Recv-Q     Send-Q         Local Address:Port            Peer Address:Port     Process                                     
udp       UNCONN     0          0                    0.0.0.0:5353                 0.0.0.0:*         users:(("avahi-daemon",pid=753,fd=12))     
udp       UNCONN     0          0                    0.0.0.0:54863                0.0.0.0:*         users:(("avahi-daemon",pid=753,fd=14))     
udp       UNCONN     0          0                  127.0.0.1:323                  0.0.0.0:*         users:(("chronyd",pid=805,fd=5))           
udp       UNCONN     0          0                       [::]:5353                    [::]:*         users:(("avahi-daemon",pid=753,fd=13))     
udp       UNCONN     0          0                       [::]:59410                   [::]:*         users:(("avahi-daemon",pid=753,fd=15))     
udp       UNCONN     0          0                      [::1]:323                     [::]:*         users:(("chronyd",pid=805,fd=6))           
tcp       LISTEN     0          128                127.0.0.1:631                  0.0.0.0:*         users:(("cupsd",pid=947,fd=7))             
tcp       LISTEN     0          128                  0.0.0.0:22                   0.0.0.0:*         users:(("sshd",pid=952,fd=3))              
tcp       LISTEN     0          128                    [::1]:631                     [::]:*         users:(("cupsd",pid=947,fd=6))             
tcp       LISTEN     0          128                     [::]:22                      [::]:*         users:(("sshd",pid=952,fd=4))              
```

---

## Next Phase
Proceed to **[Phase 3: OpenSSH Hardening & Backup Pipeline](../phase-03-ssh-backups)** to configure Ed25519 key-based authentication, harden `/etc/ssh/sshd_config`, and build compressed `tar`/`rsync` backup transfers over the isolated `10.10.10.0/24` network.