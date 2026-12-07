# DHCP Server Lab with Vagrant (`isc-dhcp-server`) - RBC

This repository contains the automated deployment and technical documentation for a virtualized network infrastructure built with **Vagrant** and **VirtualBox** on Debian (`debian/bullseye64`), implementing an authoritative DHCP server (`isc-dhcp-server`) with NAT routing, dynamic IP address allocation, and MAC-based static reservations.

---

## Table of Contents
1. [Network Architecture](#1-network-architecture)
2. [Exam Quick-Reference Cheat Sheet](#2-exam-quick-reference-cheat-sheet)
3. [Repository Structure](#3-repository-structure)
4. [Vagrant Configuration (`Vagrantfile`)](#4-vagrant-configuration-vagrantfile)
5. [DHCP Server Configuration (`dhcpd.conf`)](#5-dhcp-server-configuration-dhcpdconf)
6. [Verification & Diagnostic Commands](#6-verification--diagnostic-commands)
7. [Key DHCP Theory for Exams](#7-key-dhcp-theory-for-exams)

---

## 1. Network Architecture

The topology consists of three virtual machines connected to an isolated VirtualBox internal network named **`intnet`** (`192.168.57.0/24`), alongside Vagrant's default NAT interface (`eth0`) used for SSH management and outbound Internet access:

| Machine | Role | Internal Interface (`eth1`) | IP Configuration | Description |
| :--- | :--- | :--- | :--- | :--- |
| **`srv`** | DHCP Server + NAT Router | `192.168.57.10` | Static | Runs `isc-dhcp-server` listening on `eth1` and routes internal subnet traffic out to the Internet (`eth0`). |
| **`c1`** | Dynamic DHCP Client | `192.168.57.20` – `.50` | Dynamic (`dhcp`) | Automatically receives its IP address, subnet mask, default gateway, and DNS servers from the dynamic pool. |
| **`printer`** | Reserved-IP DHCP Client | `192.168.57.111` *(or `.100`)* | Dynamic with MAC reservation | Identified by its fixed MAC address `08:00:27:11:22:33`, always receiving the same reserved IP address. |

---

## 2. Exam Quick-Reference Cheat Sheet

### Substitution Checklist (What to Update for Different Exam Requirements)
| Parameter | Current Value in Repo | Where to Update It |
| :--- | :--- | :--- |
| **Network & Netmask** | `192.168.57.0` / `255.255.255.0` | `Vagrantfile` (`srv` IP) and `subnet` declaration in `dhcpd.conf`. |
| **Dynamic IP Range** | `192.168.57.20` to `192.168.57.50` | `range` directive inside `subnet` in `dhcpd.conf`. |
| **Default Gateway** | `192.168.57.10` | `option routers` directive in `dhcpd.conf`. |
| **Domain & DNS Servers** | `rbc.test` / `10.0.0.2, 4.4.4.4` | `option domain-name` and `option domain-name-servers` in `dhcpd.conf`. |
| **Listening Interface** | `eth1` | `INTERFACESv4="eth1"` in `/etc/default/isc-dhcp-server`. |
| **Reserved MAC & IP** | `08:00:27:11:22:33` -> `.111` | `Vagrantfile` (`mac: "080027112233"`, no colons) and `host` block in `dhcpd.conf` (with colons). |
| **Lease Timers** | `86400`s (1 day) / `7200`s (2 hours) | `default-lease-time` and `max-lease-time` (in seconds). |

### Essential Exam Commands (Validation & Troubleshooting)
```bash
# 1. Validate dhcpd.conf syntax before restarting (inside srv)
sudo dhcpd -t -cf /etc/dhcp/dhcpd.conf

# 2. Restart and check DHCP service status (inside srv)
sudo systemctl restart isc-dhcp-server
sudo systemctl status isc-dhcp-server

# 3. Verify the daemon is listening on UDP port 67
sudo ss -lunp | grep 67

# 4. Inspect active leases issued by the server (inside srv)
cat /var/lib/dhcp/dhcpd.leases

# 5. Force an IP renewal on a client (inside c1 or printer)
sudo dhclient -r eth1 && sudo dhclient -v eth1
ip -4 addr show eth1
cat /etc/resolv.conf
ip route
```

---

## 3. Repository Structure

```text
.
├── .gitignore      # Ignores the local .vagrant/ state directory
├── Vagrantfile     # Defines VMs (srv, c1, printer) and automated shell provisioning
├── dhcpd.conf      # Standalone ISC DHCP server configuration template
└── README.md       # Technical documentation and exam quick-reference guide
```

---

## 4. Vagrant Configuration (`Vagrantfile`)

The `Vagrantfile` automates the entire lab deployment in a single `vagrant up`:
* Disables automatic `vagrant-vbguest` updates to prevent kernel header compilation issues during boot.
* Attaches the secondary network interface (`eth1`) to the isolated internal network (`virtualbox__intnet: "intnet"`).
* On **`srv`**, installs `isc-dhcp-server`, sets `INTERFACESv4="eth1"` in `/etc/default/isc-dhcp-server`, writes `/etc/dhcp/dhcpd.conf`, enables IPv4 packet forwarding (`net.ipv4.ip_forward=1`), and configures NAT (`MASQUERADE`) on `eth0` so internal clients can reach external networks.
* On **`printer`**, sets the static MAC address `080027112233` (formatted without colons as required by Vagrant) so it matches the `host` reservation on the server.

```ruby
Vagrant.configure("2") do |config|
  config.vm.box = "debian/bullseye64"
  
  if Vagrant.has_plugin?("vagrant-vbguest")
    config.vbguest.auto_update = false
  end

  # Servidor DHCP
  config.vm.define "srv" do |srv|
    srv.vm.network "private_network", ip: "192.168.57.10", virtualbox__intnet: "intnet"
    
    srv.vm.provision "shell", inline: <<-SHELL
      export DEBIAN_FRONTEND=noninteractive
      
      apt-get update
      apt-get install -y isc-dhcp-server

      sed -i 's/INTERFACESv4=""/INTERFACESv4="eth1"/g' /etc/default/isc-dhcp-server

      cat << 'EOF' > /etc/dhcp/dhcpd.conf
default-lease-time 86400;
max-lease-time 691200;
option domain-name "rbc.test";
option domain-name-servers 10.0.0.2, 4.4.4.4;

subnet 192.168.57.0 netmask 255.255.255.0 {
    range 192.168.57.20 192.168.57.50;
    option routers 192.168.57.10;
}

host printer {
    hardware ethernet 08:00:27:11:22:33;
    fixed-address 192.168.57.111;
    default-lease-time 7200;
    max-lease-time 7200;
}
EOF

      sysctl -w net.ipv4.ip_forward=1
      iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

      systemctl restart isc-dhcp-server
    SHELL
  end

  # Cliente 1
  config.vm.define "c1" do |c1|
    c1.vm.network "private_network", type: "dhcp", virtualbox__intnet: "intnet"
  end

  # Impresora con MAC fija
  config.vm.define "printer" do |printer|
    printer.vm.network "private_network", mac: "080027112233", type: "dhcp", virtualbox__intnet: "intnet"
  end
end
```

---

## 5. DHCP Server Configuration (`dhcpd.conf`)

The `/etc/dhcp/dhcpd.conf` file is organized into three sections:
1. **Global Parameters:** Sets a 24-hour (`86400` s) default lease time and an 8-day (`691200` s) maximum lease time, assigns `rbc.test` as the search domain, and pushes `10.0.0.2` and `4.4.4.4` as DNS resolvers.
2. **Subnet Declaration (`subnet 192.168.57.0`):** Defines the dynamic address pool from `.20` to `.50` (31 available addresses) and sets `192.168.57.10` (`srv`) as the default gateway (`option routers`).
3. **Static MAC Reservation (`host printer`):** Maps MAC address `08:00:27:11:22:33` to a fixed IP outside the dynamic pool (`192.168.57.111` in the `Vagrantfile` provisioning script, or `192.168.57.100` in the standalone `dhcpd.conf` template) with a dedicated 2-hour (`7200` s) lease duration.

```dhcpd
# --- Global Parameters ---
default-lease-time 86400;                     # Default lease: 1 day (86400 sec)
max-lease-time 691200;                        # Maximum lease: 8 days (691200 sec)
option domain-name "rbc.test";                # Domain name pushed to clients
option domain-name-servers 10.0.0.2, 4.4.4.4; # Global DNS servers

# --- Subnet Declaration (Dynamic Pool) ---
subnet 192.168.57.0 netmask 255.255.255.0 {
  range 192.168.57.20 192.168.57.50;          # Dynamic allocation range for clients (c1)
  option routers 192.168.57.10;               # Default gateway (srv)
}

# --- Static Reservation by MAC Address (Printer) ---
host printer {
  hardware ethernet 08:00:27:11:22:33;         # Device MAC address
  fixed-address 192.168.57.111;               # Reserved static IP (.100 in standalone template)
  default-lease-time 7200;                    # Specific lease duration: 2 hours
  max-lease-time 7200;
}
```

---

## 6. Verification & Diagnostic Commands

### On the DHCP Server (`vagrant ssh srv`)
```bash
# 1. Validate configuration file syntax
sudo dhcpd -t

# 2. Verify the service is active and running
sudo systemctl status isc-dhcp-server

# 3. Confirm the daemon is bound to UDP port 67
sudo ss -lun

# 4. View all issued leases
cat /var/lib/dhcp/dhcpd.leases

# 5. Follow DHCP server logs in real time
sudo journalctl -u isc-dhcp-server -f
```

### On the Clients (`vagrant ssh c1` and `vagrant ssh printer`)
```bash
# 1. Verify the IP address assigned to eth1
# - On c1: must fall within 192.168.57.20 - 192.168.57.50
# - On printer: must be 192.168.57.111 (or .100) with MAC 08:00:27:11:22:33
ip a show eth1

# 2. Verify the default gateway points to srv (192.168.57.10)
ip route

# 3. Verify search domain and DNS servers received via DHCP
cat /etc/resolv.conf
```

---

## 7. Key DHCP Theory for Exams

1. **How does the DHCP DORA process work?**
   * **D**iscover: The client broadcasts a `DHCPDISCOVER` packet (`0.0.0.0` -> `255.255.255.255`, source UDP port `68`, destination UDP port `67`) to locate available DHCP servers.
   * **O**ffer: The server replies with a `DHCPOFFER` proposing an available IP address, subnet mask, gateway, DNS servers, and lease duration.
   * **R**equest: The client broadcasts a `DHCPREQUEST` formally accepting the offered parameters.
   * **A**cknowledge: The server sends a `DHCPACK` confirming the lease and records it in `/var/lib/dhcp/dhcpd.leases`.
2. **Why must `printer`'s `fixed-address` (`192.168.57.111`) be outside the dynamic `range` (`20`–`50`)?**
   `isc-dhcp-server` does not automatically exclude `fixed-address` entries from a dynamic `range`. If a reserved IP were inside the dynamic pool, the server could lease that IP to another client while `printer` is offline, causing an IP address conflict when `printer` reconnects.
3. **Why is `INTERFACESv4="eth1"` set in `/etc/default/isc-dhcp-server`?**
   In Vagrant, `eth0` is VirtualBox's internal NAT management adapter. Listening on `eth0` would interfere with VirtualBox's built-in DHCP service or cause `isc-dhcp-server` to fail due to having no `subnet` declaration matching `10.0.2.0/24`.
4. **What happens when a client reaches 50% (`T1`) and 87.5% (`T2`) of its `default-lease-time`?**
   At 50% (`T1`), the client sends a unicast `DHCPREQUEST` directly to the original DHCP server to renew its lease; if no reply arrives by 87.5% (`T2`), it broadcasts a `DHCPREQUEST` to renew with any available DHCP server on the network.
