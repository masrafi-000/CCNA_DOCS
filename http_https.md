
# HTTP vs HTTPS (Hypertext Transfer Protocol)

## 1. Definition

### HTTP (Hypertext Transfer Protocol)

HTTP is an application-layer protocol used for communication between a client (web browser) and a web server. It defines how requests and responses are exchanged over a network.

- HTTP transfers data without encryption by default.
- Data is transmitted in plaintext.
- Default port: 80.
- Commonly uses TCP for transport.

### HTTPS (Hypertext Transfer Protocol Secure)

HTTPS is the secure version of HTTP that uses TLS (Transport Layer Security) to encrypt communication between a client and a web server.

- HTTPS encrypts transmitted data using TLS.
- Protects data from unauthorized access during transmission.
- Provides confidentiality, integrity, and server authentication.
- Default port: 443.

**Key Difference:**
- HTTP = Communication without built-in encryption.
- HTTPS = HTTP communication protected by TLS encryption.

---

## 2. Why Do We Need It?

### Why do we need HTTP?

HTTP provides a standard communication method between web browsers and web servers.

Without HTTP:
- Browsers and servers would not have a common web communication protocol.
- Websites could not exchange web resources through standardized requests and responses.

### Why do we need HTTPS?

HTTP does not provide encryption by itself. Therefore, sensitive information can be exposed if intercepted during transmission.

HTTPS solves these security problems:

1. **Confidentiality:** Encrypts data to prevent unauthorized parties from reading it.
2. **Integrity:** Helps detect whether transmitted data has been modified.
3. **Authentication:** Verifies the server's identity using a digital certificate.
4. **Privacy:** Protects sensitive information such as passwords, payment details, and personal data.

---

## 3. How Does It Work?

### A. How HTTP Works

HTTP follows a Client-Server Request-Response model.

Step-by-step process:

1. The user enters a website URL in the browser.
2. The browser resolves the domain name using DNS.
3. The browser establishes a connection with the web server.
4. The browser sends an HTTP request.
5. The server processes the request.
6. The server sends an HTTP response.
7. The browser displays the requested webpage.

Example HTTP Request:

```http
GET / HTTP/1.1
Host: example.com
```

Example HTTP Response:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

### B. How HTTPS Works

HTTPS uses HTTP over TLS to establish secure communication.

Step-by-step process:

1. The user enters an HTTPS URL in the browser.
2. The browser resolves the domain name using DNS.
3. The browser establishes a TCP connection for HTTP/1.1 or HTTP/2.
4. The browser and server perform a TLS handshake.
5. The server sends its digital certificate.
6. The browser verifies the certificate, including its validity, domain name, and certificate chain.
7. The browser and server establish shared session keys using a secure key exchange mechanism.
8. Encrypted HTTP communication begins.
9. The browser and server exchange encrypted requests and responses.

**Important:** Modern TLS versions, such as TLS 1.3, use ephemeral key exchange methods such as ECDHE. The server's private key is not normally used to decrypt a session key sent by the browser.

### C. HTTP Request Methods

| Method | Description |
|---|---|
| GET | Retrieves data from the server |
| POST | Sends data to create or process a resource |
| PUT | Creates or completely replaces a resource |
| PATCH | Partially updates a resource |
| DELETE | Deletes a resource |

### D. HTTP Status Codes

| Status Code | Meaning |
|---|---|
| 200 | OK |
| 201 | Created |
| 301 | Moved Permanently |
| 302 | Found |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 500 | Internal Server Error |
| 502 | Bad Gateway |
| 503 | Service Unavailable |

### E. HTTP Versions

| Version | Description |
|---|---|
| HTTP/1.0 | Early HTTP version |
| HTTP/1.1 | Persistent connections and widely supported HTTP version |
| HTTP/2 | Binary framing, multiplexing, and header compression |
| HTTP/3 | Uses QUIC over UDP for transport |

**Important:**
- HTTP/1.1 and HTTP/2 commonly use TCP.
- HTTP/3 uses QUIC, which runs over UDP.
- HTTPS is not an HTTP version. It means HTTP communication protected by TLS.

---

## 4. Network Diagram

### A. HTTP Communication

```text
+------------------+             +------------------+
|                  |             |                  |
|  Client/Browser  |             |   Web Server     |
|                  |             |                  |
|  192.168.1.10    |             |  203.0.113.10    |
|                  |             |                  |
+------------------+             +------------------+
         |                                |
         |                                |
         |------ HTTP Request ---------->|
         |         Port 80                |
         |                                |
         |<----- HTTP Response ----------|
         |         Port 80                |
         |                                |
         +--------------------------------+

Data is transmitted without HTTP encryption.
```

### B. HTTPS Communication

```text
+------------------+             +------------------+
|                  |             |                  |
|  Client/Browser  |             |   Web Server     |
|                  |             |                  |
|  192.168.1.10    |             |  203.0.113.10    |
|                  |             |                  |
+------------------+             +------------------+
         |                                |
         |                                |
         |------ TCP Connection -------->|
         |         Port 443               |
         |                                |
         |<---- TLS Handshake ----------->|
         |                                |
         |<---- Certificate --------------|
         |                                |
         |---- Key Exchange ------------->|
         |                                |
         |<=== Encrypted HTTP Data ======>|
         |                                |
         +--------------------------------+

HTTP communication is protected by TLS encryption.
```

### C. Packet Flow

For HTTPS over TCP:

```text
Application Layer: HTTP
        |
        v
Security Layer: TLS
        |
        v
Transport Layer: TCP (Port 443)
        |
        v
Network Layer: IP
        |
        v
Data Link Layer: Ethernet
        |
        v
Physical Layer: Bits
```

For HTTP/3:

```text
HTTP/3
   |
   v
QUIC (TLS 1.3 integrated)
   |
   v
UDP (Port 443)
   |
   v
IP
   |
   v
Ethernet
```

---

## 5. Important Terms

| Term | Definition |
|---|---|
| HTTP | Hypertext Transfer Protocol |
| HTTPS | Hypertext Transfer Protocol Secure |
| TLS | Transport Layer Security |
| SSL | Secure Sockets Layer, an obsolete predecessor of TLS |
| Digital Certificate | A digital document used to authenticate a server's identity |
| CA | Certificate Authority that issues digital certificates |
| Public Key | A cryptographic key that can be shared publicly |
| Private Key | A secret cryptographic key controlled by its owner |
| Encryption | Converting readable data into an unreadable format |
| Decryption | Converting encrypted data back into readable data |
| Session Key | A temporary symmetric key used to encrypt communication |
| Handshake | Initial process used to establish a secure connection |
| Plaintext | Data in its original readable form |
| Ciphertext | Encrypted and unreadable data |
| DNS | Domain Name System, which resolves domain names into IP addresses |
| Port 80 | Default HTTP port |
| Port 443 | Default HTTPS port |
| QUIC | A transport protocol built on UDP and used by HTTP/3 |

### Three Main Security Properties of HTTPS

1. **Confidentiality:** Keeps transmitted information private through encryption.
2. **Integrity:** Detects unauthorized modification of data.
3. **Authentication:** Helps verify the identity of the communicating server.

---

## 6. Configuration

HTTP and HTTPS are application-layer protocols. They are not configured as routing protocols on Cisco routers.

However, Cisco IOS devices can control access to HTTP and HTTPS services.

### A. Enable HTTP Server on Cisco Router

```cisco
enable
configure terminal

ip http server

end
```

Explanation:
- `ip http server` enables the router's HTTP management interface.
- HTTP uses TCP port 80 by default.

### B. Enable HTTPS Server on Cisco Router

```cisco
enable
configure terminal

hostname R1
ip domain-name lab.local

crypto key generate rsa modulus 2048

ip http secure-server

end
```

Explanation:
- `hostname R1` sets the router hostname.
- `ip domain-name lab.local` configures the domain name.
- `crypto key generate rsa modulus 2048` generates an RSA key pair.
- `ip http secure-server` enables the HTTPS management interface.

Note:
- Exact commands and supported key sizes depend on the Cisco IOS version and device.
- Configure authentication and access restrictions before exposing management services.

### C. Configure Local Authentication

```cisco
configure terminal

username admin privilege 15 secret StrongPassword123

ip http authentication local

end
```

Explanation:
- Creates a local administrator account.
- Configures the HTTP management service to use local authentication.

### D. Disable HTTP and Keep HTTPS

```cisco
configure terminal

no ip http server
ip http secure-server

end
```

This disables the HTTP management interface while keeping HTTPS enabled.

### E. Restrict Management Access Using ACL

```cisco
configure terminal

ip access-list standard MGMT-ACCESS
 permit 192.168.10.0 0.0.0.255
 deny any

ip http access-class MGMT-ACCESS

end
```

Explanation:
- Allows management access from the 192.168.10.0/24 network.
- Blocks other source networks from accessing the HTTP management service.
- The access-class also applies to the IOS HTTP management service, including HTTPS on supported platforms.

---

## 7. Verification

Use the following Cisco IOS commands to verify HTTP and HTTPS services.

### A. Check HTTP and HTTPS Status

```cisco
show ip http server status
```

Displays:
- HTTP server status.
- HTTPS server status.
- HTTP and HTTPS port information.
- Authentication configuration.

### B. Check RSA Keys

```cisco
show crypto key mypubkey rsa
```

Displays the configured RSA public keys.

### C. Check Access Control Lists

```cisco
show access-lists
```

Displays configured ACL entries and matching counters.

### D. Check TCP Connections

```cisco
show tcp brief
```

Displays TCP connection information.

### E. Verify from a Web Browser

HTTP:

```text
http://192.168.10.1
```

HTTPS:

```text
https://192.168.10.1
```

Note: A browser may show a certificate warning when using a self-signed certificate or an IP address that does not match the certificate.

### F. Verify Using Linux Terminal

Test HTTP:

```bash
curl -I http://example.com
```

Test HTTPS:

```bash
curl -I https://example.com
```

Check TLS certificate:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

---

## 8. Troubleshooting

| Problem | Possible Cause | Solution |
|---|---|---|
| Website not opening | DNS resolution failure | Check DNS configuration |
| Connection refused | Server service is not running | Check web server status |
| HTTP website unavailable | TCP port 80 blocked | Check firewall and ACL |
| HTTPS website unavailable | TCP port 443 blocked | Check firewall and ACL |
| Certificate warning | Invalid or expired certificate | Install a valid certificate |
| TLS handshake failure | TLS version or cipher incompatibility | Check TLS configuration |
| 404 Not Found | Requested resource does not exist | Check URL and server resources |
| 403 Forbidden | Access is denied | Check permissions and access rules |
| 502 Bad Gateway | Upstream server problem | Check reverse proxy and backend |
| 503 Service Unavailable | Server temporarily unavailable | Check server health and resources |

### Useful Linux Troubleshooting Commands

Check HTTP connectivity:

```bash
curl -v http://example.com
```

Check HTTPS connectivity:

```bash
curl -v https://example.com
```

Check port 80:

```bash
nc -zv example.com 80
```

Check port 443:

```bash
nc -zv example.com 443
```

Check DNS resolution:

```bash
nslookup example.com
```

Check TLS certificate:

```bash
openssl s_client -connect example.com:443 -servername example.com
```

---

## 9. Real-world Use Cases

### HTTP Use Cases

HTTP may still be used for:
- Local development environments.
- Internal testing services.
- Redirecting HTTP requests to HTTPS.
- Isolated networks where encryption is handled separately.

### HTTPS Use Cases

HTTPS is commonly used in enterprise networks for:

1. **Banking Applications:** Protects financial information during transmission.
2. **E-commerce Websites:** Secures customer information and payment-related communication.
3. **Enterprise Portals:** Protects employee login sessions and internal web applications.
4. **Cloud Services:** Secures communication between clients and cloud-hosted applications.
5. **API Communication:** Protects data exchanged between frontend applications and backend APIs.
6. **Remote Management:** Provides encrypted access to web-based network device management interfaces.

### Enterprise Network Example

```text
        Internet
           |
           |
      +---------+
      | Firewall|
      +---------+
           |
           |
      +---------+
      |  Router |
      +---------+
           |
           |
      +---------+
      |  Switch |
      +---------+
           |
      +----+-----+
      |          |
      v          v
+-----------+ +-----------+
| Web Server| | API Server|
| HTTPS 443 | | HTTPS 443 |
+-----------+ +-----------+
```

Enterprise users access internal and external applications through secure HTTPS connections.

---

## 10. Interview Questions

### Q1. What is HTTP?

**Answer:** HTTP is an application-layer protocol used for communication between web clients and web servers through a request-response model.

### Q2. What is HTTPS?

**Answer:** HTTPS is the secure version of HTTP that uses TLS encryption to protect communication between clients and servers.

### Q3. What is the default port of HTTP and HTTPS?

**Answer:**
- HTTP: TCP Port 80.
- HTTPS: TCP Port 443.

### Q4. What is the main difference between HTTP and HTTPS?

**Answer:** HTTP does not provide built-in encryption, whereas HTTPS uses TLS to encrypt communication and provide authentication and integrity.

### Q5. What is TLS?

**Answer:** TLS is a cryptographic protocol that provides secure communication over a network.

### Q6. What is an SSL certificate?

**Answer:** An SSL/TLS certificate is a digital certificate used to authenticate a server's identity and establish trusted secure communication.

### Q7. What is a Certificate Authority (CA)?

**Answer:** A Certificate Authority is a trusted organization that issues and digitally signs certificates to verify identities.

### Q8. What happens during a TLS handshake?

**Answer:** The client and server negotiate security parameters, authenticate the server using its certificate, establish shared session keys, and prepare for encrypted communication.

### Q9. Can HTTPS prevent all cyberattacks?

**Answer:** No. HTTPS protects data during transmission, but it cannot prevent all attacks, such as phishing, malware, compromised servers, or application vulnerabilities.

### Q10. What is the difference between SSL and TLS?

**Answer:** SSL is the older security protocol, while TLS is its modern and more secure successor. Modern HTTPS uses TLS.

### Q11. What is HTTP/3?

**Answer:** HTTP/3 is the third major version of HTTP. It uses QUIC over UDP instead of TCP.

### Q12. Does HTTPS use TCP or UDP?

**Answer:**
- HTTP/1.1 and HTTP/2 over HTTPS use TCP.
- HTTP/3 uses QUIC over UDP.

### Q13. What are the three main security properties of HTTPS?

**Answer:**
1. Confidentiality.
2. Integrity.
3. Authentication.

### Q14. What is the purpose of Port 443?

**Answer:** TCP port 443 is the default port for HTTPS over TCP. HTTP/3 uses UDP port 443 by default.

---

## 11. My Own Explanation

HTTP and HTTPS are application-layer protocols used for communication between a web browser and a web server.

HTTP uses a request-response communication model. The browser sends an HTTP request, and the server returns an HTTP response. HTTP does not provide built-in encryption, so transmitted data may be readable if intercepted.

HTTPS is the secure version of HTTP. It uses TLS to encrypt communication between the client and server.

During the TLS handshake, the browser verifies the server's digital certificate and establishes shared session keys. After that, HTTP requests and responses are exchanged through an encrypted connection.

The main difference is that HTTP does not provide built-in encryption, whereas HTTPS provides confidentiality, integrity, and server authentication.

**Important Points to Remember:**

- HTTP = Port 80.
- HTTPS = Port 443.
- HTTP = No built-in encryption.
- HTTPS = HTTP + TLS.
- TLS = Transport Layer Security.
- CA = Certificate Authority.
- HTTP/1.1 and HTTP/2 = TCP.
- HTTP/3 = QUIC over UDP.
- HTTPS provides Confidentiality, Integrity, and Authentication.
