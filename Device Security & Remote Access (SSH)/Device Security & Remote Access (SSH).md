# Cisco Device Security & Remote Access (SSH) Configuration

**Topic:** CCNA – Network Access / Security Fundamentals
**Platform:** Cisco IOS (Routers & Switches)

---

## 1. Overview

Securing management access to Cisco devices is a core CCNA requirement. This note covers:

- Securing privileged EXEC and console/VTY access
- Password encryption
- Login banners
- Enabling SSH and disabling Telnet
- Verification and troubleshooting

**Why SSH over Telnet?** Telnet sends all data, including credentials, in clear text on TCP/23. SSH (TCP/22) encrypts the session.

---

## 2. Sample Topology

```
[ PC-Admin ] ---- [ SW1 ] ---- [ R1 ]
 192.168.1.10      VLAN 1      192.168.1.1
```

| Device | Interface | IP Address     | Subnet Mask   |
|--------|-----------|----------------|---------------|
| R1     | G0/0      | 192.168.1.1    | 255.255.255.0 |
| SW1    | VLAN 1    | 192.168.1.2    | 255.255.255.0 |
| PC     | NIC       | 192.168.1.10   | 255.255.255.0 |

---

## 3. Basic Device Hardening

### 3.1 Hostname and Domain Name

```
Router> enable
Router# configure terminal
Router(config)# hostname R1
R1(config)# ip domain-name lab.local
```

> The hostname and domain name are both required to generate RSA keys.

### 3.2 Privileged EXEC Password

```
R1(config)# enable secret StrongP@ss123
```

- `enable secret` stores the password hashed (MD5 / Type 5, or Type 8/9 on newer IOS).
- Avoid `enable password`; it is stored in clear text unless encrypted.

### 3.3 Console Line Security

```
R1(config)# line console 0
R1(config-line)# password ConsoleP@ss
R1(config-line)# login
R1(config-line)# exec-timeout 5 0
R1(config-line)# logging synchronous
R1(config-line)# exit
```

### 3.4 Encrypt Plain-Text Passwords

```
R1(config)# service password-encryption
```

- Applies Type 7 encryption (weak, easily reversible). It only prevents casual viewing in `show running-config`.

### 3.5 Minimum Password Length and Login Protection

```
R1(config)# security passwords min-length 10
R1(config)# login block-for 120 attempts 3 within 60
R1(config)# login delay 3
```

- Blocks login attempts for 120 seconds after 3 failures within 60 seconds.

### 3.6 Login Banner

```
R1(config)# banner motd # Authorized Access Only! Disconnect immediately if you are not authorized. #
```

---

## 4. Configure Local User Authentication

```
R1(config)# username admin privilege 15 secret Adm1nP@ss
R1(config)# username operator privilege 1 secret Op3rP@ss
```

- Use `secret` (hashed) instead of `password`.
- Privilege 15 = full access; privilege 1 = user EXEC.

---

## 5. SSH Configuration

### 5.1 Prerequisites

| Requirement        | Command / Detail                              |
|--------------------|-----------------------------------------------|
| Hostname           | `hostname R1` (not the default)               |
| Domain name        | `ip domain-name lab.local`                    |
| IOS image          | Must support crypto features (K9 image)       |
| Local user account | `username admin privilege 15 secret ...`      |
| RSA key pair       | `crypto key generate rsa`                     |

### 5.2 Generate RSA Keys

```
R1(config)# crypto key generate rsa modulus 2048
```

- Minimum modulus of **768 bits** is required for SSHv2; **2048** is recommended.
- To remove existing keys: `crypto key zeroize rsa`

### 5.3 Enable SSH Version 2

```
R1(config)# ip ssh version 2
R1(config)# ip ssh time-out 60
R1(config)# ip ssh authentication-retries 3
```

### 5.4 Configure VTY Lines for SSH Only

```
R1(config)# line vty 0 4
R1(config-line)# login local
R1(config-line)# transport input ssh
R1(config-line)# exec-timeout 5 0
R1(config-line)# exit
```

| Command                    | Purpose                                      |
|----------------------------|----------------------------------------------|
| `login local`              | Authenticate against the local user database |
| `transport input ssh`      | Allow only SSH; blocks Telnet                |
| `exec-timeout 5 0`         | Disconnect idle sessions after 5 minutes     |

> On some platforms, use `line vty 0 15` to cover all 16 VTY lines.

### 5.5 Restrict SSH Access with an ACL (Optional, Recommended)

```
R1(config)# ip access-list standard SSH-ACCESS
R1(config-std-nacl)# permit 192.168.1.10
R1(config-std-nacl)# deny any log
R1(config-std-nacl)# exit
R1(config)# line vty 0 4
R1(config-line)# access-class SSH-ACCESS in
```

---

## 6. Switch Management Interface (Layer 2 Switch)

```
SW1(config)# interface vlan 1
SW1(config-if)# ip address 192.168.1.2 255.255.255.0
SW1(config-if)# no shutdown
SW1(config-if)# exit
SW1(config)# ip default-gateway 192.168.1.1
```

> A Layer 2 switch needs an SVI with an IP address and a default gateway to be managed remotely from another subnet.

---

## 7. Verification Commands

| Command                    | Description                                    |
|----------------------------|------------------------------------------------|
| `show ip ssh`              | SSH version, timeout, and retries              |
| `show ssh`                 | Active SSH sessions                            |
| `show running-config`      | Review security configuration                  |
| `show users`               | Currently connected users                      |
| `show crypto key mypubkey rsa` | Display generated RSA public keys          |
| `show login`               | Login block and attempt status                 |

### Connecting from a Client

```
PC> ssh -l admin 192.168.1.1
```

From a Cisco device:

```
R1# ssh -l admin 192.168.1.2
```

---

## 8. Troubleshooting

| Symptom                                   | Likely Cause                                   | Fix                                           |
|-------------------------------------------|------------------------------------------------|-----------------------------------------------|
| `crypto key generate rsa` not accepted    | Missing hostname or domain name                | Set `hostname` and `ip domain-name`           |
| Connection refused                        | `transport input ssh` missing or no RSA keys   | Verify VTY config and generate keys           |
| Authentication fails                      | No local user or `login local` missing         | Create user and apply `login local`           |
| Cannot reach device                       | IP/gateway/VLAN issue                          | Check connectivity with `ping`                |
| SSH version mismatch                      | Client supports only SSHv1                     | Use a client supporting SSHv2                 |
| Blocked after failed attempts             | `login block-for` triggered                    | Wait, or use `clear login ...` / console      |

Useful debug commands (use with caution in production):

```
R1# debug ip ssh
R1# undebug all
```

---

## 9. Complete Configuration (Quick Reference)

```
hostname R1
ip domain-name lab.local
!
enable secret StrongP@ss123
service password-encryption
security passwords min-length 10
login block-for 120 attempts 3 within 60
!
username admin privilege 15 secret Adm1nP@ss
!
crypto key generate rsa modulus 2048
ip ssh version 2
ip ssh time-out 60
ip ssh authentication-retries 3
!
banner motd # Authorized Access Only! #
!
ip access-list standard SSH-ACCESS
 permit 192.168.1.10
 deny any log
!
line console 0
 password ConsoleP@ss
 login
 exec-timeout 5 0
 logging synchronous
!
line vty 0 4
 login local
 transport input ssh
 access-class SSH-ACCESS in
 exec-timeout 5 0
!
end
write memory
```

---

## 10. Security Best Practices

- Use SSHv2 only; disable Telnet on all VTY lines.
- Use `secret` for all credentials; avoid `password` where possible.
- Use RSA keys of 2048 bits or larger.
- Restrict management access with ACLs.
- Set `exec-timeout` on console and VTY lines.
- Disable unused ports: `shutdown`.
- Disable unnecessary services: `no ip http server`, `no cdp run` (where not needed).
- Prefer centralized AAA (TACACS+/RADIUS) in production environments.
- Save changes with `copy running-config startup-config`.

---

## 11. CCNA Exam Key Points

- SSH uses **TCP port 22**; Telnet uses **TCP port 23**.
- SSH requires: **hostname, domain name, RSA keys, local user, VTY configuration**.
- `login local` uses the local user database; `login` alone uses the line password.
- `enable secret` takes precedence over `enable password`.
- `service password-encryption` uses weak Type 7 encryption.
- `transport input ssh` restricts VTY access to SSH only.
- Layer 2 switches require an **SVI IP** and **default gateway** for remote management.

---

## 12. References

- Cisco IOS Security Configuration Guides
- Cisco CCNA 200-301 Official Cert Guide
- Cisco Packet Tracer / GNS3 lab practice

---

*Note: Passwords shown are examples for lab use only. Never use them in production.*
