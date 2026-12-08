
# SSH (Secure Shell) Protocol

## 1. Definition

**English Definition:**

SSH (Secure Shell) is a cryptographic network protocol used to securely access, manage, and transfer data between remote devices over an unsecured network.

SSH provides:
- Encryption
- Authentication
- Data Integrity
- Secure Remote Access
- Port Forwarding (Tunneling)

**Key Information:**
- Protocol: SSH
- Default Port: TCP 22
- Transport Protocol: TCP
- OSI Layer: Layer 7 (Application Layer)
- Current Protocol Version: SSH-2
- Common Implementation: OpenSSH

---

## 2. Why Do We Need It?

SSH solves the security problems associated with insecure remote management protocols such as Telnet.

### Problems with Telnet

Telnet transmits data in plaintext.

For example:

```text
Username: admin
Password: admin123
```

Anyone capturing network traffic may be able to read the credentials.

### How SSH Solves These Problems

1. Encrypts communication between client and server.
2. Prevents unauthorized access through authentication.
3. Protects data integrity during transmission.
4. Provides secure remote device management.
5. Supports secure file transfer.
6. Supports port forwarding and tunneling.

### SSH vs Telnet

| Feature | SSH | Telnet |
|---|---|---|
| Default Port | TCP 22 | TCP 23 |
| Encryption | Yes | No |
| Authentication | Password / Public Key | Usually Password |
| Data Protection | Encrypted | Plaintext |
| Security | Secure | Insecure |
| Remote Management | Yes | Yes |

**Note:** Always prefer SSH over Telnet for managing production network devices.

---

## 3. How Does It Work?

SSH establishes an encrypted communication channel between an SSH Client and an SSH Server.

### Step-by-Step SSH Connection Process

**Step 1: TCP Connection Establishment**

The SSH Client initiates a TCP connection to the SSH Server.

Default destination port: TCP 22.

TCP Three-Way Handshake:

```text
Client                         Server
  |                               |
  |---------- SYN --------------->|
  |<--------- SYN-ACK ------------|
  |---------- ACK --------------->|
  |                               |
  |====== TCP Connected ==========|
```

**Step 2: SSH Version Exchange**

Client and Server exchange their SSH protocol identification strings.

Example:

```text
Client: SSH-2.0-OpenSSH_10.0
Server: SSH-2.0-OpenSSH_9.6
```

SSH-2 is the modern protocol version.

**Step 3: Key Exchange**

Client and Server negotiate cryptographic algorithms and perform a Key Exchange.

Common Key Exchange Algorithms:
- Diffie-Hellman (DH)
- Elliptic Curve Diffie-Hellman (ECDH)

Both sides independently derive a shared secret.

The shared secret is used to derive session encryption keys.

**Important:** The shared secret itself is not transmitted over the network.

**Step 4: Server Authentication**

The SSH Server proves its identity using its Host Key.

The Client verifies the Server's Host Key.

On the first connection, the Client may ask the user to verify the Server's fingerprint.

The trusted Host Key is generally stored in:

```text
~/.ssh/known_hosts
```

This helps protect against Man-in-the-Middle (MITM) attacks.

**Step 5: User Authentication**

The Server verifies the identity of the user.

Common authentication methods:

1. Password Authentication
2. Public Key Authentication

**Step 6: Encrypted Communication**

After successful authentication, the Client and Server exchange encrypted SSH data.

The user can now execute remote commands.

Example:

```bash
whoami
hostname
ip addr
```

### SSH Cryptography

SSH uses both asymmetric and symmetric cryptography.

#### Asymmetric Cryptography

Uses two mathematically related keys:

- Public Key: Can be shared.
- Private Key: Must remain secret.

Used for:
- Digital Signatures
- Authentication
- Key Exchange mechanisms

#### Symmetric Cryptography

Uses the same secret key for encryption and decryption.

Used for:
- Encrypting SSH session traffic
- Decrypting received data

Examples of symmetric ciphers:
- AES
- ChaCha20-Poly1305

**Why does SSH use both?**

Asymmetric cryptography helps establish trust and secure key exchange, while symmetric cryptography provides efficient encryption for ongoing communication.

---

## 4. Network Diagram

### Basic SSH Network Topology

```text
+-----------------------+
|       SSH Client      |
|                       |
| IP: 192.168.10.10     |
| Source Port: 52341    |
+-----------------------+
           |
           |
           | TCP Connection
           | Destination Port: 22
           |
           v
+-----------------------+
|       SSH Server      |
|                       |
| IP: 192.168.10.100    |
| Listening Port: 22   |
+-----------------------+
```

### SSH Packet Flow

```text
SSH Client                       SSH Server
192.168.10.10                    192.168.10.100
     |                                 |
     |------ TCP SYN ----------------->|
     |<----- TCP SYN-ACK --------------|
     |------ TCP ACK ----------------->|
     |                                 |
     |------ SSH Version Exchange ---->|
     |<----- SSH Version Exchange -----|
     |                                 |
     |------ Key Exchange ------------>|
     |<----- Key Exchange -------------|
     |                                 |
     |------ User Authentication ----->|
     |<----- Authentication Result ----|
     |                                 |
     |====== Encrypted Session ========|
     |                                 |
     |------ SSH Commands ------------>|
     |<----- SSH Responses ------------|
```

### Packet Encapsulation

```text
Application Layer: SSH Data
          |
Transport Layer: TCP Header + SSH Data
          |
Network Layer: IP Header + TCP Segment
          |
Data Link Layer: Ethernet Header + IP Packet + FCS
          |
Physical Layer: Bits
```

### Important Network Information

| Field | Example |
|---|---|
| Source IP | 192.168.10.10 |
| Destination IP | 192.168.10.100 |
| Source Port | 52341 |
| Destination Port | 22 |
| Transport Protocol | TCP |
| Application Protocol | SSH |

---

## 5. Important Terms

| Term | Definition |
|---|---|
| SSH | Secure Shell |
| OpenSSH | Popular SSH implementation |
| SSH Client | Device initiating SSH connection |
| SSH Server | Device accepting SSH connection |
| TCP | Transmission Control Protocol |
| Port 22 | Default SSH TCP port |
| Public Key | Shareable cryptographic key |
| Private Key | Secret cryptographic key |
| Host Key | Key used by SSH Server to prove its identity |
| Key Exchange | Process of establishing shared cryptographic secrets |
| RSA | Public-key cryptographic algorithm |
| Ed25519 | Digital signature algorithm |
| Cipher | Encryption algorithm |
| Ciphertext | Encrypted data |
| Plaintext | Original readable data |
| Authentication | Verifying identity |
| Encryption | Protecting data confidentiality |
| Integrity | Ensuring data has not been modified |
| Tunneling | Carrying traffic through another connection |
| Port Forwarding | Forwarding traffic from one port to another endpoint |
| MITM | Man-in-the-Middle Attack |
| Brute-force | Repeatedly guessing credentials |
| VTY | Virtual Terminal lines on Cisco devices |
| Bastion Host | Hardened intermediate server for remote access |
| authorized_keys | File containing permitted SSH public keys |
| known_hosts | File containing trusted SSH server host keys |

### SSH Key Files

```text
~/.ssh/
├── id_ed25519          # Private Key
├── id_ed25519.pub      # Public Key
├── authorized_keys     # Authorized Client Public Keys
└── known_hosts         # Trusted Server Host Keys
```

**Important:** Never share your private key.

---

## 6. Configuration

### A. Cisco Router SSH Configuration

**Network Topology:**

```text
PC1                         R1
192.168.10.10               192.168.10.1
     |                           |
     +---------------------------+
```

**IP Addressing Table**

| Device | Interface | IP Address |
|---|---|---|
| PC1 | FastEthernet0 | 192.168.10.10/24 |
| R1 | G0/0/0 | 192.168.10.1/24 |

### Step 1: Basic Router Configuration

```cisco
enable
configure terminal

hostname R1

interface gigabitEthernet 0/0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
exit
```

Explanation:
- `hostname R1`: Sets Router hostname.
- `ip address`: Assigns IP address.
- `no shutdown`: Enables the interface.

### Step 2: Configure Domain Name

```cisco
ip domain-name lab.local
```

Explanation:

Sets the domain name required by Cisco IOS when generating RSA keys.

### Step 3: Create Local User

```cisco
username admin privilege 15 secret StrongPassword@123
```

Explanation:
- `username admin`: Creates a local user.
- `privilege 15`: Assigns the highest privilege level.
- `secret`: Configures a protected password.

### Step 4: Generate RSA Key

```cisco
crypto key generate rsa modulus 2048
```

Explanation:

Generates a 2048-bit RSA key pair used by the SSH server.

### Step 5: Enable SSH Version 2

```cisco
ip ssh version 2
```

Explanation:

Enables SSH Version 2.

### Step 6: Configure VTY Lines

```cisco
line vty 0 4
 login local
 transport input ssh
 exec-timeout 5 0
exit
```

Explanation:

| Command | Purpose |
|---|---|
| `line vty 0 4` | Selects VTY lines |
| `login local` | Uses local username database |
| `transport input ssh` | Allows SSH only |
| `exec-timeout 5 0` | Disconnects idle sessions after 5 minutes |

### Step 7: Save Configuration

```cisco
end
copy running-config startup-config
```

### Complete Cisco SSH Configuration

```cisco
enable
configure terminal

hostname R1
ip domain-name lab.local

username admin privilege 15 secret StrongPassword@123

crypto key generate rsa modulus 2048
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
 exec-timeout 5 0
exit

end
copy running-config startup-config
```

Note: The RSA generation command may have slightly different syntax depending on IOS version.

### Step 8: Connect from PC

From PC Command Prompt:

```bash
ssh -l admin 192.168.10.1
```

Alternative:

```bash
ssh admin@192.168.10.1
```

Enter the configured password to access the router.

### B. Linux SSH Server Configuration

Install OpenSSH Server:

```bash
sudo apt update
sudo apt install openssh-server -y
```

Enable and start SSH:

```bash
sudo systemctl enable --now ssh
```

Check SSH service:

```bash
sudo systemctl status ssh
```

Generate SSH Key Pair:

```bash
ssh-keygen -t ed25519 -C "admin@server"
```

Copy Public Key to Server:

```bash
ssh-copy-id admin@192.168.10.100
```

Connect to Server:

```bash
ssh admin@192.168.10.100
```

### C. SSH Port Forwarding

**Local Port Forwarding:**

```bash
ssh -L 5433:192.168.20.50:5432 admin@192.168.10.100
```

Forwards local TCP Port 5433 to the Database Server's TCP Port 5432 through the SSH Server.

**Remote Port Forwarding:**

```bash
ssh -R 8080:localhost:3000 admin@192.168.10.100
```

Forwards a remote listening port to a local service.

**Dynamic Port Forwarding:**

```bash
ssh -D 1080 admin@192.168.10.100
```

Creates a local SOCKS proxy on Port 1080.

---

## 7. Verification

### Cisco IOS Verification Commands

| Command | Purpose |
|---|---|
| `show ip ssh` | Verifies SSH version and status |
| `show crypto key mypubkey rsa` | Displays RSA public key information |
| `show running-config` | Displays active configuration |
| `show running-config \| section line vty` | Checks VTY configuration |
| `show users` | Displays active user sessions |
| `show ip interface brief` | Checks interface status |
| `show tcp brief all` | Displays TCP connections (if supported) |

### Linux Verification Commands

**Check SSH Service:**

```bash
sudo systemctl status ssh
```

**Check Listening Port:**

```bash
sudo ss -tlnp | grep :22
```

**Test TCP Port Connectivity:**

```bash
nc -zv 192.168.10.100 22
```

**Test SSH Connection:**

```bash
ssh -v admin@192.168.10.100
```

**Check SSH Logs:**

```bash
sudo journalctl -u ssh
```

**Check SSH Client Version:**

```bash
ssh -V
```

---

## 8. Troubleshooting

### Common SSH Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Connection timed out | Firewall or routing issue | Check routing and firewall rules |
| Connection refused | SSH service stopped or no listener | Start SSH service and check Port 22 |
| Permission denied | Incorrect username, password or key | Verify authentication settings |
| Host key verification failed | Server Host Key changed | Verify the fingerprint before updating known_hosts |
| No route to host | Routing or network issue | Check IP address and routing table |
| SSH key authentication failed | Incorrect permissions or wrong key | Check authorized_keys and key permissions |

### Troubleshooting Workflow

```text
1. Check IP Connectivity
        |
        v
   ping SERVER_IP
        |
        v
2. Check TCP Port 22
        |
        v
   nc -zv SERVER_IP 22
        |
        v
3. Check SSH Service
        |
        v
   systemctl status ssh
        |
        v
4. Check SSH Configuration
        |
        v
   sshd -t
        |
        v
5. Check Authentication
        |
        v
   ssh -vvv user@SERVER_IP
        |
        v
6. Analyze Server Logs
        |
        v
   journalctl -u ssh
```

### Important Troubleshooting Notes

- Ping failure does not always mean SSH is unavailable.
- Check TCP Port 22 separately.
- Verify the correct destination IP.
- Check whether the SSH service is running.
- Verify VTY configuration on Cisco devices.
- Check firewall and ACL rules.
- Verify Host Key fingerprints before trusting a new server identity.

---

## 9. Real-world Use Cases

### 1. Remote Router and Switch Management

Network Engineers use SSH to configure and troubleshoot Cisco Routers, Switches, and Firewalls.

### 2. Linux Server Administration

System Administrators use SSH to:
- Install packages.
- Manage services.
- Modify configuration files.
- Monitor system resources.
- Troubleshoot server issues.

### 3. Secure File Transfer

SSH supports secure file transfer through:
- SCP (Secure Copy Protocol)
- SFTP (SSH File Transfer Protocol)

### 4. Bastion Host Management

Enterprise networks use hardened Bastion Hosts as controlled entry points for accessing private infrastructure.

### 5. Database Access

Administrators use SSH Local Port Forwarding to securely access private databases without exposing database ports directly to the Internet.

### 6. Infrastructure Automation

SSH is commonly used by automation tools such as Ansible to manage remote Linux servers and network infrastructure.

### 7. Network Security Monitoring

Security teams monitor SSH authentication logs to identify:
- Unauthorized login attempts.
- Brute-force attacks.
- Suspicious remote access.
- Compromised SSH keys.

---

## 10. Interview Questions

### Q1. What is SSH?

**Answer:** SSH is a cryptographic network protocol used for secure remote access and management of devices over an unsecured network.

### Q2. What is the default SSH port?

**Answer:** TCP Port 22.

### Q3. Which transport protocol does SSH use?

**Answer:** SSH uses TCP for reliable communication.

### Q4. Which OSI Layer does SSH operate on?

**Answer:** SSH is generally classified as an Application Layer (Layer 7) protocol.

### Q5. What is the difference between SSH and Telnet?

**Answer:** SSH encrypts communication, whereas Telnet transmits data in plaintext.

### Q6. What is SSH Key Authentication?

**Answer:** It is an authentication method that uses a public-private key pair. The Client proves possession of its private key using a digital signature, which the Server verifies using the corresponding public key.

### Q7. What is the difference between Public Key and Private Key?

**Answer:** A Public Key can be shared, while a Private Key must remain secret.

### Q8. What is an SSH Host Key?

**Answer:** A Host Key is a cryptographic key used by an SSH Server to prove its identity to connecting clients.

### Q9. What is SSH Port Forwarding?

**Answer:** Port Forwarding allows network traffic to travel through an SSH connection to reach another service or endpoint.

### Q10. What is the difference between Local and Remote Port Forwarding?

**Answer:**
- Local Forwarding (`-L`): A local port forwards traffic to a remote destination.
- Remote Forwarding (`-R`): A remote listening port forwards traffic to a destination reachable from the SSH Client.

### Q11. What is the difference between SSH and IPsec?

**Answer:** SSH secures SSH sessions and forwarded connections at the application level, while IPsec protects IP traffic at the network layer.

### Q12. What is a Man-in-the-Middle Attack?

**Answer:** It is an attack where an attacker intercepts or attempts to manipulate communication between two parties.

### Q13. How do you enable SSH on a Cisco Router?

**Answer:**

```cisco
hostname R1
ip domain-name lab.local
username admin privilege 15 secret Password123

crypto key generate rsa modulus 2048
ip ssh version 2

line vty 0 4
 login local
 transport input ssh
```

### Q14. How do you verify SSH on a Cisco Router?

**Answer:**

```cisco
show ip ssh
show users
show running-config | section line vty
```

### Q15. How can you secure an SSH Server?

**Answer:**
- Use SSH-2.
- Prefer Public Key Authentication.
- Disable root login.
- Use strong credentials.
- Restrict access using Firewall and ACLs.
- Protect Private Keys.
- Monitor SSH logs.
- Regularly review and revoke unused keys.

---

## 11. My Own Explanation

### Explain SSH Without Looking at Notes

SSH (Secure Shell) is a secure remote management protocol that allows us to access and manage remote devices over an unsecured network.

It works over TCP Port 22 and is generally classified as an Application Layer protocol.

Unlike Telnet, SSH encrypts communication between the Client and Server.

First, the Client establishes a TCP connection with the Server. Then they exchange protocol versions, negotiate cryptographic algorithms, perform Key Exchange, and authenticate the Server and User.

SSH uses asymmetric cryptography for authentication and key exchange mechanisms, and symmetric cryptography for encrypting session data.

SSH supports Password and Public Key Authentication.

Network Engineers use SSH to remotely manage Routers, Switches, Linux Servers, transfer files, and access private network services through Port Forwarding.

In enterprise networks, SSH is an essential tool for secure infrastructure management.

### My Own Explanation - Practice Checklist

- [ ] Can I explain SSH in my own words?
- [ ] Can I explain why SSH is more secure than Telnet?
- [ ] Can I explain the SSH connection process?
- [ ] Can I explain Public Key and Private Key?
- [ ] Can I explain SSH Key Authentication?
- [ ] Can I explain why SSH uses TCP Port 22?
- [ ] Can I configure SSH on a Cisco Router?
- [ ] Can I troubleshoot SSH connection failures?
- [ ] Can I explain SSH Port Forwarding?
- [ ] Can I describe real-world SSH security use cases?

---

## Quick Revision

| Topic | Key Information |
|---|---|
| Full Form | Secure Shell |
| Default Port | TCP 22 |
| Transport Protocol | TCP |
| OSI Layer | Layer 7 |
| Current Protocol | SSH-2 |
| Authentication | Password / Public Key |
| Encryption | Symmetric Cryptography |
| Key Exchange | DH / ECDH-based methods |
| Digital Signature | RSA / Ed25519 |
| File Transfer | SCP / SFTP |
| Local Forwarding | `-L` |
| Remote Forwarding | `-R` |
| Dynamic Forwarding | `-D` |
| Cisco Verification | `show ip ssh` |

**Remember:** SSH provides secure remote access through encryption, authentication, and data integrity. It is one of the most important protocols for Network Engineers, System Administrators, and Network Security Engineers.
