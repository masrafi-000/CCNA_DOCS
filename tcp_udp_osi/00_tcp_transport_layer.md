
# Transport Layer (TCP/IP Model)

## 1. Definition

**The Transport Layer is responsible for providing end-to-end communication between applications running on different devices across a network.**

It provides process-to-process communication using port numbers and supports segmentation, reassembly, error recovery, and flow control.

The two main Transport Layer protocols are:

1. TCP (Transmission Control Protocol)
2. UDP (User Datagram Protocol)

### Main Responsibilities

- Application-to-application delivery.
- Segmentation and reassembly.
- Port addressing.
- Reliable data transmission (TCP).
- Flow control (TCP).
- Error detection using checksums.
- Multiplexing and demultiplexing.

**PDU:**
- TCP: Segment
- UDP: Datagram

---

## 2. Why Do We Need It?

The Transport Layer is needed because a device may run multiple network applications simultaneously.

For example, one computer may use:

- A web browser.
- An email application.
- An SSH client.
- A DNS resolver.
- A video streaming application.

The Transport Layer ensures that incoming data reaches the correct application.

### Problems It Solves

1. Identifies applications using port numbers.
2. Divides large application data into smaller segments.
3. Reassembles received data.
4. Provides reliable delivery through TCP.
5. Detects transmission errors using checksums.
6. Controls data transmission rates.
7. Supports multiple simultaneous application connections.

### Real-world Example

Suppose you are using:

- HTTPS on TCP port 443.
- SSH on TCP port 22.
- DNS on UDP port 53.

All these applications can communicate through the same network interface.

The Transport Layer uses port numbers to distinguish their communication endpoints.

---

## 3. How Does It Work?

The Transport Layer works differently depending on whether TCP or UDP is used.

### A. TCP Communication

TCP provides reliable, connection-oriented communication.

Suppose a client wants to download a file from a server.

#### Step 1: Application Generates Data

The application creates data that needs to be transmitted.

#### Step 2: TCP Connection Establishment

TCP establishes a connection using a Three-Way Handshake.

```text
CLIENT                         SERVER
  |                               |
  |----------- SYN -------------->|
  |                               |
  |<--------- SYN + ACK ----------|
  |                               |
  |----------- ACK -------------->|
  |                               |
  |       CONNECTION READY        |
```

#### Step 3: Segmentation

TCP divides the application data into smaller segments.

Each TCP segment contains:

- Source Port
- Destination Port
- Sequence Number
- Acknowledgment Number
- Flags
- Window Size
- Checksum
- Data

#### Step 4: Data Transmission

TCP sends segments to the destination.

#### Step 5: Acknowledgment

The receiver acknowledges successfully received data.

#### Step 6: Retransmission

If TCP detects missing data, it can retransmit the required data.

#### Step 7: Reassembly

TCP reconstructs the ordered byte stream.

#### Step 8: Application Delivery

The received data is delivered to the correct application using the destination port.

### B. UDP Communication

UDP provides connectionless communication.

#### Step 1: Application Generates Data

An application creates a message.

#### Step 2: UDP Adds Header

UDP adds:

- Source Port
- Destination Port
- Length
- Checksum

#### Step 3: Data Transmission

UDP sends the datagram without establishing a connection.

#### Step 4: Receiver Processes Data

The destination device checks the UDP header and delivers the datagram to the correct application.

UDP does not provide built-in acknowledgments, sequencing, or retransmission.

### TCP vs UDP Workflow

```text
              APPLICATION DATA
                     |
                     v
              TRANSPORT LAYER
                     |
             +-------+-------+
             |               |
             v               v
           TCP               UDP
             |               |
      Three-Way          No Handshake
      Handshake               |
             |               |
      Segmentation        UDP Header
             |               |
      Sequence Number         |
             |               |
      Acknowledgment          |
             |               |
      Retransmission          |
             |               |
             +-------+-------+
                     |
                     v
                IP LAYER
```

---

## 4. Network Diagram

### Transport Layer Communication

```text
             CLIENT DEVICE
        +----------------------+
        |  Web Browser         |
        |  SSH Client          |
        |  DNS Client          |
        +----------+-----------+
                   |
                   v
        +----------------------+
        |   TRANSPORT LAYER    |
        |                      |
        | TCP Port: 443        |
        | TCP Port: 22         |
        | UDP Port: 53         |
        +----------+-----------+
                   |
                   v
              IP LAYER
                   |
                   v
              NETWORK
                   |
                   v
             SERVER DEVICE
        +----------------------+
        |   TRANSPORT LAYER    |
        |                      |
        | Destination Port     |
        | Application Delivery |
        +----------+-----------+
                   |
                   v
        +----------------------+
        |  Web Server          |
        |  SSH Service         |
        |  DNS Service         |
        +----------------------+
```

### TCP Three-Way Handshake

```text
CLIENT                         SERVER
  |                               |
  |  SYN, Seq=x                   |
  |------------------------------>|
  |                               |
  |  SYN-ACK, Seq=y, Ack=x+1      |
  |<------------------------------|
  |                               |
  |  ACK, Ack=y+1                 |
  |------------------------------>|
  |                               |
  |      TCP CONNECTION           |
  |         ESTABLISHED           |
```

### TCP Segment Structure

```text
+-------------------------------+
| Source Port                   |
+-------------------------------+
| Destination Port              |
+-------------------------------+
| Sequence Number               |
+-------------------------------+
| Acknowledgment Number         |
+-------------------------------+
| Data Offset | Flags           |
+-------------------------------+
| Window Size                   |
+-------------------------------+
| Checksum                      |
+-------------------------------+
| Urgent Pointer                |
+-------------------------------+
| Options (Optional)            |
+-------------------------------+
| Application Data              |
+-------------------------------+
```

---

## 5. Important Terms

| Term | Definition |
|---|---|
| TCP | Reliable, connection-oriented transport protocol. |
| UDP | Connectionless transport protocol with low overhead. |
| Port Number | A 16-bit identifier for a transport-layer communication endpoint. |
| Segment | TCP Protocol Data Unit. |
| Datagram | UDP Protocol Data Unit. |
| Segmentation | Dividing application data into smaller pieces. |
| Reassembly | Reconstructing the received data stream. |
| Three-Way Handshake | TCP connection establishment process. |
| SYN | TCP flag used to initiate a connection. |
| ACK | TCP acknowledgment flag. |
| FIN | TCP flag used for graceful connection termination. |
| RST | TCP flag used to reset a connection. |
| Sequence Number | Identifies the position of bytes in a TCP stream. |
| Acknowledgment Number | Identifies the next byte expected by the receiver. |
| Flow Control | Prevents a sender from overwhelming the receiver. |
| Sliding Window | TCP mechanism for controlling the amount of unacknowledged data. |
| Retransmission | Sending missing or unacknowledged TCP data again. |
| Multiplexing | Supporting multiple application communications. |
| Demultiplexing | Delivering received data to the appropriate application. |
| MSS | Maximum TCP payload size in a segment. |
| Checksum | Used to detect corruption in transmitted data. |

### TCP vs UDP

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable delivery mechanisms | No built-in delivery guarantee |
| Ordering | Yes | No guarantee |
| Handshake | Three-Way Handshake | No handshake |
| Retransmission | Yes | No built-in retransmission |
| Flow Control | Yes | No built-in flow control |
| Header Size | Minimum 20 bytes | 8 bytes |
| Speed | More overhead | Less overhead |
| PDU | Segment | Datagram |

### Common Port Numbers

| Port | Protocol | Purpose |
|---|---|---|
| 20, 21 | FTP | File Transfer |
| 22 | SSH | Secure Remote Access |
| 23 | Telnet | Remote Terminal |
| 25 | SMTP | Email Sending |
| 53 | DNS | Name Resolution |
| 67, 68 | DHCP | Dynamic IP Configuration |
| 80 | HTTP | Web Communication |
| 110 | POP3 | Email Retrieval |
| 123 | NTP | Time Synchronization |
| 143 | IMAP | Email Synchronization |
| 443 | HTTPS | Secure Web Communication |
| 3389 | RDP | Remote Desktop |

### TCP Connection Termination

TCP commonly uses a four-segment FIN/ACK exchange for graceful connection termination.

```text
CLIENT                         SERVER
  |                               |
  |----------- FIN -------------->|
  |<---------- ACK ---------------|
  |<---------- FIN ---------------|
  |----------- ACK -------------->|
  |                               |
  |      CONNECTION CLOSED        |
```

---

## 6. Configuration

TCP and UDP operate automatically on network devices. Cisco IOS does not normally require a command to enable TCP or UDP globally.

We configure IP connectivity and services, then verify Transport Layer communication.

### A. Configure Router Interfaces

```cisco
enable
configure terminal

interface gigabitEthernet 0/0/0
 ip address 192.168.10.1 255.255.255.0
 no shutdown
 exit

interface gigabitEthernet 0/0/1
 ip address 192.168.20.1 255.255.255.0
 no shutdown
 exit

end
write memory
```

### B. Configure SSH Service

```cisco
configure terminal

hostname R1
ip domain-name lab.local

username admin secret StrongPassword123

crypto key generate rsa modulus 2048

ip ssh version 2

line vty 0 4
 login local
 transport input ssh
 exit

end
write memory
```

This enables SSH access to the router on TCP port 22.

### C. Configure an Extended ACL to Permit HTTPS

```cisco
configure terminal

access-list 101 permit tcp 192.168.10.0 0.0.0.255 host 192.168.20.10 eq 443

interface gigabitEthernet 0/0/0
 ip access-group 101 in
 exit

end
write memory
```

**Explanation:**

- `access-list 101`: Creates an extended ACL.
- `permit tcp`: Allows TCP traffic.
- `192.168.10.0`: Source network.
- `host 192.168.20.10`: Destination server.
- `eq 443`: Matches destination TCP port 443.
- `ip access-group 101 in`: Applies the ACL inbound.

Important: An extended ACL has an implicit deny at the end. Add other required permit statements before applying it to avoid unintentionally blocking other traffic.

---

## 7. Verification

### Cisco IOS Commands

**1. Verify SSH Configuration**

```cisco
show ip ssh
```

**2. Check Active SSH Sessions**

```cisco
show ssh
```

**3. Check ACL Configuration**

```cisco
show access-lists
```

**4. Check Interface Statistics**

```cisco
show interfaces
```

### Linux Commands

**5. View TCP and UDP Sockets**

```bash
ss -tulnp
```

**6. View Established TCP Connections**

```bash
ss -tn state established
```

**7. Test TCP Port 443**

```bash
nc -zv 192.168.20.10 443
```

**8. Test SSH Port**

```bash
nc -zv 192.168.20.10 22
```

**9. Capture TCP Packets**

```bash
sudo tcpdump -i any tcp
```

### Wireshark Filters

```text
tcp
```

Show SYN packets:

```text
tcp.flags.syn == 1
```

Show SYN-ACK packets:

```text
tcp.flags.syn == 1 && tcp.flags.ack == 1
```

Show TCP retransmissions:

```text
tcp.analysis.retransmission
```

Show HTTPS traffic:

```text
tcp.port == 443
```

---

## 8. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| TCP Connection Refused | Service not listening | Check server application. |
| Connection Timeout | Firewall or routing issue | Check connectivity and firewall. |
| TCP Retransmission | Packet loss or congestion | Inspect packet loss and link errors. |
| Slow TCP Communication | High latency or congestion | Analyze network performance. |
| SSH Not Working | SSH configuration issue | Verify SSH settings. |
| Port Unreachable | Incorrect destination port | Verify service port. |
| Connection Reset | Server or firewall sends RST | Inspect server logs and firewall rules. |
| Application Not Receiving Data | Incorrect port or service binding | Check listening sockets. |

### Troubleshooting Commands

```bash
# Check listening ports
ss -tulnp

# Check established TCP connections
ss -tn state established

# Test a TCP port
nc -zv 192.168.20.10 443

# Capture TCP packets
sudo tcpdump -i any tcp

# Check packet loss
ping 192.168.20.10

# Trace network path
traceroute 192.168.20.10
```

### Troubleshooting Method

1. Verify IP connectivity.
2. Check whether the destination port is correct.
3. Check whether the server service is running.
4. Verify firewall and ACL rules.
5. Inspect TCP handshake packets.
6. Check retransmissions and packet loss.
7. Verify application logs.

---

## 9. Real-world Use Cases

### 1. Enterprise Web Applications

TCP carries HTTP/1.1 and HTTP/2 traffic between clients and web servers.

### 2. Database Communication

Applications use TCP connections to communicate with database servers such as PostgreSQL and MySQL.

### 3. Remote Administration

SSH uses TCP port 22 for secure remote administration.

### 4. File Transfer

FTP and other TCP-based file transfer services use reliable data delivery.

### 5. Video Conferencing

Real-time media commonly uses UDP to reduce latency. TCP may be used for signaling or fallback communication.

### 6. DNS Infrastructure

DNS commonly uses UDP port 53, while TCP port 53 is also used for operations such as zone transfers and responses requiring TCP.

### 7. Enterprise Firewalls

Firewalls inspect TCP/UDP ports, connection states, and traffic rules to control network communication.

### 8. Cloud Infrastructure

Virtual machines, containers, databases, and backend services use TCP and UDP for application communication.

---

## 10. Interview Questions

### Q1. What is the Transport Layer?

**Answer:** The Transport Layer provides end-to-end, process-to-process communication between applications on different devices.

### Q2. Which protocols operate at the Transport Layer?

**Answer:** TCP and UDP.

### Q3. What is the difference between TCP and UDP?

**Answer:** TCP provides connection-oriented and reliable delivery mechanisms, while UDP provides connectionless communication with lower overhead.

### Q4. What is a Port Number?

**Answer:** A 16-bit identifier used to identify a transport-layer communication endpoint.

### Q5. What is a Three-Way Handshake?

**Answer:** TCP connection establishment using SYN, SYN-ACK, and ACK.

### Q6. What is Segmentation?

**Answer:** Dividing application data into smaller TCP segments for transmission.

### Q7. What is Flow Control?

**Answer:** A mechanism that prevents a sender from overwhelming the receiver with data.

### Q8. What is Retransmission?

**Answer:** Sending TCP data again when the sender determines that the original data was not successfully acknowledged.

### Q9. What is the TCP Header's minimum size?

**Answer:** 20 bytes without options.

### Q10. What is the UDP Header size?

**Answer:** 8 bytes.

### Q11. What is the difference between a TCP Segment and UDP Datagram?

**Answer:** A TCP segment carries TCP control and sequencing information, while a UDP datagram contains a smaller header without built-in connection or sequencing mechanisms.

### Q12. What are SYN, ACK, FIN, and RST?

**Answer:**
- SYN: Initiates a TCP connection.
- ACK: Acknowledges received information.
- FIN: Initiates graceful connection termination.
- RST: Resets a TCP connection.

### Q13. What is Multiplexing?

**Answer:** Multiplexing allows multiple application communications to share the network through transport-layer identification.

### Q14. Which layer is responsible for application-to-application delivery?

**Answer:** Transport Layer.

### Q15. Does UDP guarantee packet delivery?

**Answer:** No. UDP does not guarantee delivery, ordering, or retransmission.

---

## 11. My Own Explanation

The Transport Layer is responsible for communication between applications running on different devices.

It uses two main protocols: TCP and UDP.

TCP provides reliable communication using a Three-Way Handshake, sequence numbers, acknowledgments, retransmission, and flow control.

UDP provides connectionless communication without built-in reliability mechanisms. It is useful for applications that prioritize low latency.

The Transport Layer also uses port numbers to identify applications.

For example, HTTPS commonly uses TCP port 443, SSH uses TCP port 22, and DNS commonly uses UDP port 53.

When application data reaches the Transport Layer, TCP divides it into segments or UDP creates datagrams. These are then passed to the Internet Layer.

**In simple words:**

Transport Layer = Application-to-application communication using TCP or UDP and port numbers.

**My Real-world Example:**

When I open a website and connect to an SSH server simultaneously, the Transport Layer uses different port numbers to distinguish these connections and deliver data to the correct applications.
