# Network-Troubleshooting
# Network Troubleshooting & Configuration Project

## 📌 Project Overview

This project demonstrates practical **IT Infrastructure and Network Administration** skills through hands-on configuration and troubleshooting of **TCP/IP, DNS, DHCP, VPN, and Wi-Fi** services.

The project is designed to simulate real-world IT support and network administration scenarios. Each lab follows a structured approach:

**Configure → Test → Troubleshoot → Identify Root Cause → Resolve → Verify**

The project includes configuration screenshots, troubleshooting evidence, command outputs, and network topology diagrams.

---

## 🎯 Project Objectives

* Configure IPv4 TCP/IP network settings.
* Configure and troubleshoot DNS name resolution.
* Configure DHCP for automatic IP address assignment.
* Configure and troubleshoot VPN connectivity.
* Configure and troubleshoot Wi-Fi connectivity and security.
* Use command-line tools for network troubleshooting.
* Analyze network connectivity problems systematically.
* Document configuration changes and troubleshooting results.

---

## 🛠️ Tools & Technologies

| Category           | Tools / Technologies              |
| ------------------ | --------------------------------- |
| Operating System   | Windows 10/11                     |
| Network Simulation | Cisco Packet Tracer               |
| Virtualization     | VirtualBox / VMware               |
| Network Protocols  | TCP/IP, DNS, DHCP, ICMP           |
| VPN                | OpenVPN / Lab VPN                 |
| Wireless           | Wi-Fi, WPA2/WPA3                  |
| Troubleshooting    | Command Prompt, PowerShell        |
| Network Testing    | ping, tracert, nslookup, ipconfig |
| Documentation      | GitHub                            |

---

## 🌐 Network Topology

The lab network consists of an Internet connection, router, core switch, servers, wired clients, Wi-Fi clients, and remote VPN users.

### Logical Topology

```text
                         INTERNET
                            |
                            |
                         ROUTER
                     /             \
                    /               \
              Server Network       VPN Connection
                    |                    |
              CORE SWITCH            VPN CLIENTS
              /    |    \
             /     |     \
        DNS/DHCP  PCs    Wi-Fi
        Servers          Clients
```

### Network Segments

| Network        | Subnet          | Purpose                |
| -------------- | --------------- | ---------------------- |
| Server Network | 192.168.10.0/24 | DNS, DHCP, File Server |
| Wired Clients  | 192.168.20.0/24 | Office computers       |
| Wi-Fi Network  | 192.168.30.0/24 | Wireless clients       |
| VPN Clients    | VPN Pool        | Remote users           |

> Replace the example IP addressing with the actual addressing used in your lab.

---

# 🔹 Lab 01 — TCP/IP Configuration

## Objective

Configure and troubleshoot IPv4 network connectivity on a Windows client.

## Configuration

Example configuration:

```text
IP Address:      192.168.20.10
Subnet Mask:     255.255.255.0
Default Gateway: 192.168.20.1
DNS Server:      192.168.10.2
```

## Commands Used

```cmd
ipconfig
ipconfig /all
ping 127.0.0.1
ping <gateway>
ping <destination>
tracert <destination>
```

## Practical Troubleshooting

1. Check the physical/Wi-Fi connection.
2. Check the IP configuration.
3. Verify the subnet mask.
4. Verify the default gateway.
5. Test the local TCP/IP stack.
6. Test gateway connectivity.
7. Test remote connectivity.
8. Identify the root cause.
9. Correct the configuration.
10. Verify connectivity.

## Evidence

Screenshots should show:

* Initial IP configuration
* Failed connectivity
* Troubleshooting commands
* Corrected configuration
* Successful connectivity

---

# 🔹 Lab 02 — DNS Configuration & Troubleshooting

## Objective

Configure DNS and troubleshoot hostname resolution problems.

## Configuration

Example:

```text
DNS Server: 192.168.10.2
Domain:     lab.local
```

Example records:

```text
server.lab.local     → 192.168.10.4
dns.lab.local        → 192.168.10.2
dhcp.lab.local       → 192.168.10.3
```

## Commands Used

```cmd
ipconfig /all
nslookup server.lab.local
nslookup google.com
ping server.lab.local
```

## Practical Scenario

The client can reach an IP address but cannot resolve a hostname.

Example:

```cmd
ping 8.8.8.8
```

works, but:

```cmd
ping google.com
```

fails.

Use:

```cmd
nslookup google.com
```

to investigate the DNS configuration.

## Resolution

Correct the DNS server configuration and verify:

```cmd
nslookup google.com
ping google.com
```

## Evidence

* DNS configuration
* Failed name resolution
* `nslookup` output
* Corrected DNS configuration
* Successful resolution

---

# 🔹 Lab 03 — DHCP Configuration & Troubleshooting

## Objective

Configure DHCP to automatically assign IP addresses to clients.

## DHCP Scope

Example:

```text
Network:       192.168.20.0/24
Start IP:      192.168.20.100
End IP:        192.168.20.200
Subnet Mask:   255.255.255.0
Gateway:       192.168.20.1
DNS Server:    192.168.10.2
```

## Client Commands

```cmd
ipconfig /all
ipconfig /release
ipconfig /renew
```

## Practical Scenario

The client does not receive an IP address.

Check:

```cmd
ipconfig /all
```

If the client receives:

```text
169.254.x.x
```

investigate the DHCP communication.

## Resolution

Restore DHCP connectivity/configuration and run:

```cmd
ipconfig /release
ipconfig /renew
```

Verify:

```cmd
ipconfig /all
```

The client should receive a valid address from the DHCP scope.

## Evidence

* DHCP scope
* Client before troubleshooting
* APIPA address, if reproduced
* DHCP renewal
* Final IP configuration

---

# 🔹 Lab 04 — VPN Configuration & Troubleshooting

## Objective

Configure a VPN connection and verify secure remote access to internal resources.

## Lab Scenario

A remote employee needs access to the internal network.

```text
Remote Client
      |
      | Encrypted VPN Tunnel
      |
   VPN Server
      |
 Internal Network
      |
  Internal Server
```

## Configuration

Document:

* VPN server address
* VPN protocol
* Authentication method
* VPN client configuration
* VPN address pool
* Internal network accessible through VPN

> Never upload real VPN credentials, certificates, private keys, passwords, or company configuration files to GitHub.

## Troubleshooting

Check:

```cmd
ipconfig
ping <VPN-server>
ping <internal-server>
tracert <internal-server>
```

Verify:

* Internet connectivity
* VPN server reachability
* Authentication
* VPN tunnel establishment
* Assigned VPN IP
* Internal route
* DNS resolution

## Verification

After establishing the VPN:

```cmd
ipconfig
ping <internal-server>
nslookup <internal-hostname>
```

## Evidence

* VPN client configuration
* VPN connection status
* Assigned VPN IP
* Internal server connectivity
* Successful verification

---

# 🔹 Lab 05 — Wi-Fi Configuration & Troubleshooting

## Objective

Configure and troubleshoot wireless network connectivity.

## Example Configuration

```text
SSID:       OfficeWiFi
Security:   WPA2/WPA3
Network:    192.168.30.0/24
Gateway:    192.168.30.1
DHCP:       Enabled
```

## Practical Scenario

A user cannot connect to the company Wi-Fi.

## Troubleshooting

Check:

1. Wi-Fi adapter status.
2. Airplane mode.
3. SSID availability.
4. Authentication/password.
5. IP address.
6. Default gateway.
7. DNS.
8. Signal strength.
9. Connectivity to gateway.

Commands:

```cmd
ipconfig /all
netsh wlan show interfaces
ping <gateway>
nslookup google.com
```

## Verification

Confirm:

```text
Connected SSID
Valid IP address
Correct gateway
Correct DNS
Successful gateway ping
Successful internet access
```

## Evidence

* Wi-Fi adapter status
* SSID connection
* IP configuration
* Gateway test
* Final internet connectivity

---

# 🔧 Troubleshooting Methodology

Every practical follows this methodology:

```text
       USER REPORTS ISSUE
               |
               ↓
       GATHER INFORMATION
               |
               ↓
       CHECK CONFIGURATION
               |
               ↓
        RUN DIAGNOSTIC TESTS
               |
               ↓
       ISOLATE THE PROBLEM
               |
               ↓
        IDENTIFY ROOT CAUSE
               |
               ↓
          APPLY FIX
               |
               ↓
       VERIFY THE SOLUTION
               |
               ↓
         DOCUMENT RESULT
```

---

# 📊 Troubleshooting Commands

| Command                      | Purpose                             |
| ---------------------------- | ----------------------------------- |
| `ipconfig /all`              | View complete IP configuration      |
| `ipconfig /release`          | Release DHCP configuration          |
| `ipconfig /renew`            | Request a new DHCP configuration    |
| `ping`                       | Test network reachability           |
| `tracert`                    | Trace the path to a destination     |
| `nslookup`                   | Test DNS resolution                 |
| `arp -a`                     | View ARP cache                      |
| `netstat`                    | View network connections            |
| `netsh wlan show interfaces` | Display Wi-Fi interface information |

---

# 📸 Evidence & Screenshots

Each practical contains evidence in the following format:

```text
01-initial-configuration.png
02-problem-reproduced.png
03-troubleshooting.png
04-root-cause.png
05-final-verification.png
```

The screenshots demonstrate the actual hands-on work performed in the lab.

---

# 📚 Skills Demonstrated

### Networking

* TCP/IP
* IPv4
* Subnetting
* Default Gateway
* DNS
* DHCP
* ICMP
* ARP
* Routing
* VPN
* Wi-Fi

### IT Infrastructure

* Network configuration
* Network troubleshooting
* Client connectivity troubleshooting
* DNS/DHCP troubleshooting
* Remote access troubleshooting
* Wireless troubleshooting
* Root-cause analysis
* Technical documentation



---

# 👩‍💻 Project Purpose

This project was created as a practical **IT Infrastructure / Technical Support portfolio project** to demonstrate hands-on network configuration, troubleshooting, and documentation skills.

**Author:** Prachi Wankar
