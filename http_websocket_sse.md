# HTTP vs SSE vs WebSocket

## 1. Definition

### HTTP (HyperText Transfer Protocol)

HTTP is an application-layer protocol that enables communication between clients and servers using a request-response model.

- Communication Pattern: Request-Response
- Direction: Client → Server → Client
- Transport: TCP (HTTP/1.1 and HTTP/2), QUIC over UDP (HTTP/3)
- Default Port: 80
- Secure Version: HTTPS (443)

### SSE (Server-Sent Events)

SSE is a web technology that allows a server to continuously send real-time event data to a client over a single, long-lived HTTP connection.

- Communication Pattern: One-way
- Direction: Server → Client
- Transport: HTTP
- Data Format: UTF-8 Text
- Browser API: EventSource

### WebSocket

WebSocket is a communication protocol that provides a persistent, full-duplex communication channel between a client and server over a single connection.

- Communication Pattern: Bidirectional
- Direction: Client ↔ Server
- Transport: TCP (Traditional WebSocket)
- Default Port: Uses the underlying HTTP(S) endpoint and port
- Secure Version: WSS

---

## 2. Why do we need it?

### Why do we need HTTP?

HTTP is used for standard communication between clients and servers.

Problems it solves:

- Allows clients to request data from servers.
- Supports web page loading and REST APIs.
- Handles file uploads and downloads.
- Supports authentication and authorization workflows.
- Supports caching through browsers and CDNs.
- Provides a standardized communication model.

Example:
A browser requests product information from an e-commerce server using HTTP.

### Why do we need SSE?

Traditional HTTP request-response does not provide continuous server push by itself.

SSE solves this problem by allowing servers to push real-time updates to clients.

Problems it solves:

- Eliminates frequent polling for server updates.
- Provides automatic reconnection.
- Supports event-based communication.
- Reduces unnecessary repeated requests.
- Allows real-time notifications and status updates.

Example:
An admin dashboard receives new order notifications without refreshing the page.

### Why do we need WebSocket?

Traditional HTTP follows a request-response communication model.

WebSocket solves the problem of continuous bidirectional communication.

Problems it solves:

- Enables real-time communication in both directions.
- Reduces repeated HTTP request overhead.
- Supports low-latency messaging.
- Supports text and binary data.
- Maintains a persistent connection.

Example:
Two users can exchange live chat messages without repeatedly sending HTTP requests.

---

## 3. How does it work?

### A. How HTTP works

Step-by-step process:

1. Client initiates an HTTP request.
2. Request travels through the network to the server.
3. Server receives and processes the request.
4. Server generates an HTTP response.
5. Response travels back to the client.
6. The request-response exchange is complete.

Example HTTP Request:

    GET /api/products HTTP/1.1
    Host: example.com

Example HTTP Response:

    HTTP/1.1 200 OK
    Content-Type: application/json

    {
      "name": "Laptop",
      "price": 50000
    }

Important:
HTTP is stateless. Each request is treated independently by default.

HTTP/1.1 and HTTP/2 can reuse connections. A new TCP connection is not necessarily required for every request.

### B. How SSE works

Step-by-step process:

1. Browser sends an HTTP GET request to the server.
2. Server accepts the request.
3. Server responds with Content-Type: text/event-stream.
4. The HTTP response remains open.
5. Server generates an event when new data becomes available.
6. Server sends the event to the client.
7. Browser receives the event and updates the UI.
8. If the connection drops, EventSource automatically attempts reconnection.

Example SSE Request:

    GET /api/events HTTP/1.1
    Host: example.com
    Accept: text/event-stream

Example SSE Response:

    HTTP/1.1 200 OK
    Content-Type: text/event-stream
    Cache-Control: no-cache

    event: new-order
    id: 101
    data: {"orderId":101,"status":"pending"}

    event: new-order
    id: 102
    data: {"orderId":102,"status":"confirmed"}

Important:
SSE supports server-to-client communication only through its event stream.

The client can still send separate HTTP requests to the server.

### C. How WebSocket works

Step-by-step process:

1. Client initiates a WebSocket connection.
2. Client sends an HTTP/1.1 Upgrade request.
3. Server checks whether WebSocket is supported.
4. Server responds with HTTP 101 Switching Protocols.
5. The connection switches from HTTP to WebSocket.
6. A persistent connection is established.
7. Client and server can send messages independently.
8. The connection remains active until either side closes it.

WebSocket Handshake Request:

    GET /chat HTTP/1.1
    Host: example.com
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
    Sec-WebSocket-Version: 13

WebSocket Handshake Response:

    HTTP/1.1 101 Switching Protocols
    Upgrade: websocket
    Connection: Upgrade
    Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

After the handshake, WebSocket messages are exchanged using WebSocket frames.

Important:
Traditional WebSocket over HTTP/1.1 uses an Upgrade handshake. WebSocket can also be established over HTTP/2 using Extended CONNECT (RFC 8441).

---

## 4. Network Diagram

### A. HTTP Communication

Topology:

    +----------+                   +----------+
    |  Client  |                   |  Server  |
    | Browser  |                   |  API     |
    +----------+                   +----------+
         |                              |
         |-------- HTTP Request ------->|
         |                              |
         |<------- HTTP Response -------|
         |                              |
         +------------------------------+

Packet Flow:

    Client
       |
       | HTTP Request
       v
    Network (TCP/IP)
       |
       v
    Server
       |
       | HTTP Response
       v
    Client

Communication Type: Request-Response

### B. SSE Communication

Topology:

    +----------+                   +----------+
    |  Client  |                   |  Server  |
    | Browser  |                   | Backend  |
    +----------+                   +----------+
         |                              |
         |-------- HTTP GET ---------->|
         |                              |
         |<------- HTTP 200 ------------|
         |     text/event-stream        |
         |                              |
         |<------- Event 1 -------------|
         |<------- Event 2 -------------|
         |<------- Event 3 -------------|
         |                              |
         +------------------------------+

Packet Flow:

    Client
       |
       | HTTP GET /events
       v
    Server
       |
       | Keep HTTP Response Open
       |
       | Event 1
       | Event 2
       | Event 3
       v
    Client

Communication Type: Server-to-Client

### C. WebSocket Communication

Topology:

    +----------+                   +----------+
    |  Client  |                   |  Server  |
    | Browser  |                   | Backend  |
    +----------+                   +----------+
         |                              |
         |----- HTTP Upgrade Request -->|
         |                              |
         |<---- 101 Switching Protocols-|
         |                              |
         |========= WebSocket ==========|
         |                              |
         |-------- Message A ---------->|
         |<------- Message B -----------|
         |-------- Message C ---------->|
         |<------- Message D -----------|
         |                              |
         +------------------------------+

Packet Flow:

    Client
       |
       | WebSocket Handshake
       v
    Server
       |
       | 101 Switching Protocols
       |
       |<==== Persistent Connection ===>|
       |
       | Client → Server
       | Server → Client
       |
       v
    Connection Closed

Communication Type: Full-Duplex

---

## 5. Important Terms

| Term | Definition |
|---|---|
| HTTP | Application-layer request-response protocol |
| HTTPS | HTTP secured using TLS |
| SSE | Server-Sent Events |
| WebSocket | Persistent bidirectional communication protocol |
| TCP | Connection-oriented transport-layer protocol |
| UDP | Connectionless transport-layer protocol |
| QUIC | Modern transport protocol built over UDP |
| Request | Message sent by a client to a server |
| Response | Message returned by a server |
| Stateless | Does not maintain request state by default |
| Persistent Connection | Connection maintained for an extended period |
| Full-Duplex | Data can travel in both directions simultaneously |
| Half-Duplex | Data can travel in both directions, but not simultaneously |
| Handshake | Initial communication used to establish a connection |
| Upgrade | Switching an HTTP/1.1 connection to another protocol |
| EventSource | Browser API used for SSE |
| Event Stream | Continuous stream of server-generated events |
| WebSocket Frame | Unit of data transmitted through WebSocket |
| Ping/Pong | WebSocket control frames used for connection health checks |
| WSS | Secure WebSocket over TLS |
| WS | WebSocket without TLS |
| Last-Event-ID | HTTP header used to resume an SSE event stream |
| Polling | Client repeatedly requests updates from the server |
| Long Polling | Server holds a request until data becomes available or a timeout occurs |
| Latency | Time taken for data to travel between endpoints |
| Proxy | Intermediate service that forwards client-server traffic |
| Reverse Proxy | Server-side intermediary that forwards requests to backend servers |
| Load Balancer | Distributes incoming traffic across multiple servers |
| Redis Pub/Sub | Messaging mechanism for distributing events between services |

### Important Protocol Details

| Protocol | Default Port |
|---|---|
| HTTP | 80 |
| HTTPS | 443 |
| WS | Usually 80 |
| WSS | Usually 443 |

Note:
WS and WSS commonly use the same ports as HTTP and HTTPS, respectively. They do not have separate mandatory default ports.

### HTTP vs SSE vs WebSocket Comparison

| Features | HTTP | SSE | WebSocket |
|---|---|---|---|
| Communication | Request-Response | One-Way | Two-Way |
| Direction | Client initiates | Server to Client | Both Directions |
| Connection | Reusable | Persistent | Persistent |
| Server Push | Not by itself | Yes | Yes |
| Client Push | HTTP Request | Separate HTTP Request | Yes |
| Data Format | Text/Binary | UTF-8 Text | Text/Binary |
| Reconnection | Application-dependent | Built-in | Manual |
| Browser API | Fetch | EventSource | WebSocket |
| Protocol | HTTP | HTTP | WebSocket |
| Best Use | REST APIs | Notifications | Live Chat |

---

## 6. Configuration

### Important Note

HTTP, SSE and WebSocket are Application-layer technologies.

They are not configured through Cisco IOS routing or switching commands.

Cisco IOS commands are used to configure the underlying network infrastructure that allows these protocols to communicate.

### A. Configure IP Connectivity on Cisco Router

Example Topology:

    PC1 ---- SW1 ---- R1 ---- Server

IP Addressing:

| Device | Interface | IP Address |
|---|---|---|
| R1 | G0/0 | 192.168.10.1/24 |
| Server | Ethernet | 192.168.10.10/24 |
| PC1 | Ethernet | 192.168.10.20/24 |

Router Configuration:

    enable
    configure terminal

    hostname R1

    interface gigabitEthernet 0/0
     ip address 192.168.10.1 255.255.255.0
     no shutdown
    exit

    end
    write memory

### B. Configure HTTP/HTTPS Management on Cisco IOS

On IOS versions supporting the commands:

    enable
    configure terminal

    ip http server
    ip http secure-server

    end
    write memory

Security Note:

Enabling the HTTP server exposes the router's management interface.
Use HTTPS and proper authentication/management ACLs.
Do not expose device management to untrusted networks.

### C. WebSocket Backend Example (Node.js)

Install:

    pnpm add ws

Server:

    const WebSocket = require("ws");

    const wss = new WebSocket.Server({
      port: 8080
    });

    wss.on("connection", (socket) => {
      console.log("Client connected");

      socket.on("message", (message) => {
        console.log("Received:", message.toString());

        socket.send("Message received");
      });

      socket.on("close", () => {
        console.log("Client disconnected");
      });
    });

    console.log("WebSocket server running on port 8080");

Client:

    const socket = new WebSocket("ws://localhost:8080");

    socket.onopen = () => {
      socket.send("Hello Server");
    };

    socket.onmessage = (event) => {
      console.log(event.data);
    };

Production Note:
Use WSS with TLS in production.

### D. SSE Backend Example (Node.js)

Server:

    const express = require("express");

    const app = express();

    app.get("/events", (req, res) => {
      res.setHeader(
        "Content-Type",
        "text/event-stream"
      );

      res.setHeader(
        "Cache-Control",
        "no-cache"
      );

      res.setHeader(
        "Connection",
        "keep-alive"
      );

      res.flushHeaders();

      const interval = setInterval(() => {
        res.write(
          `data: ${JSON.stringify({
            message: "New Update"
          })}\n\n`
        );
      }, 3000);

      req.on("close", () => {
        clearInterval(interval);
      });
    });

    app.listen(3000, () => {
      console.log("SSE server running on port 3000");
    });

Client:

    const events = new EventSource("/events");

    events.onmessage = (event) => {
      console.log(JSON.parse(event.data));
    };

Note:
Production SSE implementations must also consider heartbeat events, proxy buffering, connection cleanup and event resumption.

---

## 7. Verification

### A. Verify Network Connectivity

Cisco IOS:

    show ip interface brief

Check interface status.

    show ip route

Check routing table.

    ping 192.168.10.10

Test connectivity with the server.

    traceroute 192.168.10.10

Check the network path.

### B. Verify HTTP

Linux Terminal:

    curl -v http://example.com

Check HTTP request and response.

Check HTTPS:

    curl -v https://example.com

### C. Verify SSE

Linux Terminal:

    curl -N http://localhost:3000/events

Expected Output:

    data: {"message":"New Update"}

    data: {"message":"New Update"}

The -N option disables curl's output buffering.

### D. Verify WebSocket

Using wscat:

    pnpm add -g wscat

Connect:

    wscat -c ws://localhost:8080

Send:

    Hello Server

Expected Response:

    Message received

### E. Verify Using Wireshark

Useful display filters:

HTTP:

    http

TCP:

    tcp

TLS:

    tls

WebSocket:

    websocket

SSE:

    http.content_type contains "text/event-stream"

Note:
For HTTPS, WSS, or encrypted traffic, packet contents may not be readable without appropriate TLS decryption. Wireshark can still show connection metadata and traffic patterns.

---

## 8. Troubleshooting

### Common HTTP Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| 400 Bad Request | Invalid request | Check request syntax |
| 401 Unauthorized | Missing or invalid authentication | Check credentials/token |
| 403 Forbidden | Access denied | Check permissions |
| 404 Not Found | Incorrect endpoint | Verify URL and route |
| 500 Internal Server Error | Backend error | Check server logs |
| Connection Timeout | Network or server issue | Check connectivity and firewall |

### Common SSE Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Events not received | Incorrect response headers | Set text/event-stream |
| Delayed events | Proxy buffering | Disable proxy buffering |
| Connection closes | Server timeout | Configure keep-alive and heartbeat |
| Duplicate events | Reconnection or replay | Use event IDs |
| Too many connections | HTTP/1.1 connection limit | Consider HTTP/2 |
| Memory leak | Unclosed streams | Clean up connections |

### Common WebSocket Problems

| Problem | Possible Cause | Solution |
|---|---|---|
| Connection failed | Server unavailable | Check backend service |
| HTTP 400/403 | Invalid handshake or rejected origin | Check handshake and Origin validation |
| HTTP 502 | Reverse proxy issue | Check WebSocket upgrade support |
| Connection drops | Network timeout | Configure heartbeat |
| Messages not received | Incorrect event handling | Check message listeners |
| Duplicate messages | Reconnection logic | Add message IDs |
| Lost messages | Client disconnected | Implement message persistence |
| Scaling problems | Stateful connections | Use shared messaging infrastructure |

### Important Security Practices

1. Use HTTPS instead of HTTP in production.
2. Use WSS instead of WS in production.
3. Validate WebSocket Origin headers.
4. Authenticate WebSocket connections.
5. Implement authorization for every sensitive action.
6. Validate incoming messages.
7. Apply rate limiting.
8. Protect against Cross-Site WebSocket Hijacking.
9. Avoid putting sensitive authentication tokens in URLs.
10. Use TLS to protect data in transit.

---

## 9. Real-world Use Cases

### HTTP

Enterprise Applications:

- REST APIs
- Authentication Services
- Database CRUD Operations
- File Upload and Download
- Payment Gateways
- Microservice Communication

Examples:
- E-commerce product APIs
- Banking transactions
- Employee management systems

### SSE

Enterprise Applications:

- Monitoring Dashboards
- Live Notifications
- Deployment Status Updates
- Background Job Progress
- Stock Market Updates
- AI Response Streaming

Examples:
- Admin receives new order notifications.
- DevOps dashboard displays deployment progress.
- AI chatbot streams generated text.

### WebSocket

Enterprise Applications:

- Real-time Chat Systems
- Multiplayer Gaming
- Collaborative Applications
- Live Trading Platforms
- Real-time Tracking
- Online Meeting Applications

Examples:
- Customer support live chat.
- Collaborative document editing.
- Live delivery tracking.
- Real-time communication platforms.

### Enterprise Architecture Example

An enterprise application may use:

    Frontend (React / Next.js)
              |
              |
       Communication
              |
       +------+------+
       |      |      |
      HTTP   SSE  WebSocket
       |      |      |
       +------+------+
              |
       Backend Services
              |
       +------+------+
       |             |
    PostgreSQL     Redis
       |             |
       +------+------+
              |
       Infrastructure

Use each protocol according to the application's communication requirements.

---

## 10. Interview Questions

### Q1. What is HTTP?

Answer:
HTTP is an application-layer protocol that enables communication between clients and servers using a request-response model.

### Q2. What is SSE?

Answer:
SSE is a technology that allows servers to continuously push real-time text events to clients over an HTTP connection.

### Q3. What is WebSocket?

Answer:
WebSocket is a protocol that provides persistent, bidirectional communication between a client and server.

### Q4. What is the main difference between HTTP and WebSocket?

Answer:
HTTP follows a request-response model, whereas WebSocket provides a persistent bidirectional communication channel.

### Q5. What is the difference between SSE and WebSocket?

Answer:
SSE supports one-way server-to-client communication, whereas WebSocket supports bidirectional communication.

### Q6. What is Full-Duplex Communication?

Answer:
Full-duplex communication allows both endpoints to transmit and receive data simultaneously.

### Q7. How does a WebSocket connection start?

Answer:
A traditional WebSocket connection starts with an HTTP/1.1 Upgrade handshake. The server responds with HTTP 101 Switching Protocols if accepted.

### Q8. What does HTTP Status Code 101 mean?

Answer:
101 Switching Protocols indicates that the server accepts the requested protocol switch.

### Q9. Which protocol is better for live chat?

Answer:
WebSocket is generally better because both clients and servers need to exchange messages continuously.

### Q10. Which protocol is better for notifications?

Answer:
SSE is a suitable choice because notifications usually travel only from the server to the client.

### Q11. Does SSE use TCP?

Answer:
SSE runs over HTTP. HTTP/1.1 and HTTP/2 generally use TCP, while HTTP/3 uses QUIC over UDP.

### Q12. Does WebSocket support binary data?

Answer:
Yes. WebSocket supports both text and binary messages.

### Q13. Does SSE support automatic reconnection?

Answer:
Yes. The browser's EventSource API automatically attempts to reconnect when the connection is interrupted.

### Q14. Does WebSocket support automatic reconnection?

Answer:
No. Application-level reconnection logic must be implemented.

### Q15. What is the difference between WS and WSS?

Answer:
WS is an unencrypted WebSocket connection, whereas WSS uses TLS encryption.

### Q16. What is the purpose of Ping and Pong frames?

Answer:
They help detect whether a WebSocket connection is still alive.

### Q17. Can HTTP and WebSocket run on the same server?

Answer:
Yes. A server can provide normal HTTP APIs and WebSocket endpoints simultaneously.

### Q18. What is HTTP Polling?

Answer:
HTTP Polling is a technique where a client repeatedly sends requests to check whether new data is available.

### Q19. What is Long Polling?

Answer:
Long Polling is a technique where the server keeps an HTTP request open until new data becomes available or a timeout occurs.

### Q20. Can SSE and WebSocket be used in the same application?

Answer:
Yes. SSE can handle notifications, while WebSocket handles bidirectional communication in the same application.

---

## 11. My Own Explanation

### Explain HTTP

HTTP is a communication protocol between a client and server.

The client sends a request, and the server sends a response.

For example, when I open a website or call a REST API, HTTP is used to exchange data.

### Explain SSE

SSE allows a server to send real-time updates to a client without requiring the client to repeatedly request new data.

For example, when a new order arrives, the server can immediately notify the admin dashboard.

SSE is one-way communication.

### Explain WebSocket

WebSocket establishes a persistent connection between a client and server.

After the connection is established, both sides can send data at any time.

For example, in a live chat application, users can send and receive messages instantly.

WebSocket is bidirectional communication.

### Final Comparison to Remember

- HTTP = Request and Response.
- SSE = Server sends updates to Client.
- WebSocket = Client and Server communicate in both directions.

### My Understanding

HTTP is suitable for normal web communication.

SSE is suitable when the server needs to continuously send updates to clients.

WebSocket is suitable when both the client and server need continuous real-time communication.

The correct choice depends on the application's communication requirements, not simply on which technology is newer.