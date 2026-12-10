
# How a Request Travels

> A web request is a conversation between machines. Every step takes time, and those costs add up.

## 1. Overview

When we enter a URL in a browser, several things happen before the webpage appears.

The browser needs to:

1. Find the server's IP address using DNS.
2. Establish a connection with the server.
3. Send an HTTP request.
4. Wait for the server to process the request.
5. Retrieve data from the database if needed.
6. Receive the response.
7. Download additional resources and render the page.

Understanding this journey is important because it helps us understand network latency, performance, and scalability.

## 2. Request Lifecycle

### Step 1: DNS Resolution

**Problem:** Computers communicate using IP addresses, not domain names.

When we enter `rohitshah.dev`, the browser needs to find the corresponding IP address.

**How it works:**

- Browser checks its DNS cache.
- If not found, it asks a DNS resolver.
- The resolver finds the IP address.
- The IP address is returned to the browser.

Example:

```text
Domain: rohitshah.dev
IP: 203.0.113.7
DNS Lookup: ~20 ms
```

> Note: `203.0.113.7` is an example IP reserved for documentation.

**Key takeaway:** DNS translates human-readable domain names into IP addresses.

### Step 2: Establish a Connection

After obtaining the IP address, the browser establishes a connection with the server.

Two important handshakes happen:

**TCP Handshake**

- SYN
- SYN-ACK
- ACK

This establishes a reliable connection.

**TLS Handshake**

- Negotiates encryption parameters.
- Establishes secure communication.
- Verifies the server's identity using certificates.

Example latency assumptions:

```text
One round trip (RTT): 30 ms
TCP handshake: ~1 RTT
TLS handshake: ~1 RTT (simplified model)

Total connection setup: ~60 ms
```

Actual connection setup depends on TLS version, protocol, and whether connections are reused.

**Key takeaway:** Establishing a secure connection introduces network latency before the HTTP request is sent.

### Step 3: Send the HTTP Request

Once the connection is established, the browser sends an HTTP request.

Example:

```http
GET /products HTTP/1.1
Host: rohitshah.dev
```

The server:

- Receives the request.
- Parses the HTTP method and URL.
- Checks authentication/session information if required.
- Executes application logic.

Example latency:

```text
Network round trip: 30 ms
Server processing: 10 ms

Total: ~40 ms
```

**Key takeaway:** The server receives the request and decides what work needs to be performed.

### Step 4: Server Queries the Database

The requested product information may be stored in a database rather than directly on the application server.

The application server sends a database query.

Example:

```sql
SELECT * FROM products;
```

The database:

- Executes the query.
- Retrieves the required rows.
- Returns the results to the application server.

Example:

```text
Database query: ~15 ms
```

**Key takeaway:** Application servers and databases have separate responsibilities.

Keeping application servers stateless and storing persistent data in a database makes horizontal scaling easier.

### Step 5: Server Sends the Response

After receiving database results, the application server prepares the HTTP response.

The response may contain HTML, JSON, or other content.

Example:

```http
HTTP/1.1 200 OK
Content-Type: text/html
```

The browser downloads the response and renders the webpage.

Example:

```text
Download time: ~20 ms
Page ready: ~155 ms
```

**Key takeaway:** The browser receives the response and renders the requested page.

### Step 6: Additional Resource Requests

A webpage is rarely just HTML.

It may reference:

- Images
- CSS stylesheets
- JavaScript files
- Fonts
- Other resources

A webpage might require around 40 additional requests.

**HTTP/1.1**

- Browsers typically use multiple connections.
- Each connection has limited request concurrency.
- Requests may be queued.

**HTTP/2**

- Supports multiplexing.
- Multiple request/response streams can share one connection.
- Reduces the need to open multiple connections.

**Key takeaway:** HTTP/2 improves resource loading efficiency through multiplexing.

## 3. Request Flow Diagram

```mermaid
flowchart TD
    A[User enters URL] --> B[DNS Resolution]
    B --> C[Get Server IP]
    C --> D[TCP Handshake]
    D --> E[TLS Handshake]
    E --> F[HTTP Request]
    F --> G[Application Server]
    G --> H[Database Query]
    H --> I[Database Returns Data]
    I --> J[Server Builds Response]
    J --> K[Browser Receives Response]
    K --> L[Browser Renders HTML]
    L --> M[Loads CSS, JS and Images]
```

## 4. Latency Breakdown

Based on the simplified example from the lesson:

| Operation | Time |
|---|---:|
| DNS lookup | 20 ms |
| TCP handshake | 30 ms |
| TLS handshake | 30 ms |
| HTTP request and server work | 40 ms |
| Database query | 15 ms |
| Response download | 20 ms |
| **Total** | **155 ms** |

> These are illustrative assumptions, not universal timings. Actual latency depends on network conditions, protocol configuration, server processing, and caching.

## 5. Important Concepts Learned

| Concept | Why it matters |
|---|---|
| DNS | Converts domain names into IP addresses |
| IP Address | Identifies a network destination |
| TCP | Provides reliable transport |
| TLS | Secures communication |
| HTTP | Defines request/response communication |
| RTT | Measures network round-trip time |
| Application Server | Processes business logic |
| Database | Stores persistent application data |
| HTTP/2 | Supports multiplexed requests |
| Stateless Server | Makes horizontal scaling easier |

## 6. System Design Takeaways

1. Network latency is an important part of application performance.
2. Every additional network round trip can increase response time.
3. Database queries contribute to overall request latency.
4. Stateless application servers make horizontal scaling easier.
5. HTTP/2 improves the efficiency of loading multiple resources.
6. Connection reuse avoids repeating connection setup costs.

## 7. Interview Questions

**Q1. What happens when you enter a URL in your browser?**

DNS resolution, connection establishment, HTTP request, server processing, database interaction if needed, response delivery, and browser rendering.

**Q2. What is DNS?**

DNS translates domain names into IP addresses.

**Q3. What is RTT?**

Round Trip Time is the time required for a message to travel to a destination and for a response to return.

**Q4. What is the difference between TCP and TLS?**

TCP establishes reliable transport communication, while TLS provides encryption and authentication.

**Q5. Why do we need stateless application servers?**

They make it easier to distribute requests across multiple application server instances without depending on one server's local session state.

**Q6. How does HTTP/2 improve performance?**

It supports multiplexing, allowing multiple streams to share a single connection.

## 8. My Understanding

Write your own explanation here:

- What happens when a user enters a URL?
- Where does most of the latency come from?
- What happens if the database becomes slow?
- How could we reduce the total request time?
- Why does stateless architecture help scaling?

## 9. Further Topics to Explore

- DNS caching
- TCP vs UDP
- TLS 1.2 vs TLS 1.3
- HTTP/1.1 vs HTTP/2 vs HTTP/3
- Connection pooling
- Database connection management
- CDN and edge caching
- Stateless vs stateful architecture
