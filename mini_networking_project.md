# Mini Networking Project – Packet Analysis (RHEL VM)

### 1. DNS Query & Response

**Command run:**

```
ping -c 1 google.com
```

**Observed in tcpdump:**

```
14:17:25.665778 IP localhost.localdomain.48106 > dns.google.domain: 53715+ A? google.com. (28)
14:17:25.730688 IP dns.google.domain > localhost.localdomain.48106: 53715 1/0/0 A 142.250.192.78 (44)
14:17:25.665905 IP localhost.localdomain.48106 > dns.google.domain: 48848+ AAAA? google.com. (28)
14:17:25.730689 IP dns.google.domain > localhost.localdomain.48106: 48848 1/0/0 AAAA 2404:6800:4009:80e::200e (56)
14:17:25.768443 IP localhost.localdomain.53782 > dns.google.domain: 33312+ PTR? 78.192.250.142.in-addr.arpa. (45)
14:17:25.786707 IP dns.google.domain > localhost.localdomain.53782: 33312 1/0/0 PTR bom12s16-in-f14.1e100.net. (84)
```

**Explanation:**

* The VM (localhost.localdomain) sends **DNS queries** to Google DNS for `google.com`.
* Receives **IPv4 (142.250.192.78)** and **IPv6 (2404:6800:4009:80e::200e)** addresses.
* Performs a **PTR reverse lookup** confirming the hostname.
* Demonstrates **domain name resolution** before communication.

---

### 2. ICMP Ping (Echo Request & Reply)

**Command run:**

```
ping -c 5 google.com
```

**Observed in tcpdump:**

```
14:17:25.732334 IP localhost.localdomain > bom12s16-in-f14.1e100.net: ICMP echo request, id 1, seq 1, length 64
14:17:25.767381 IP bom12s16-in-f14.1e100.net > localhost.localdomain: ICMP echo reply, id 1, seq 1, length 64
14:17:26.735769 IP localhost.localdomain > bom12s16-in-f14.1e100.net: ICMP echo request, id 1, seq 2, length 64
14:17:26.770561 IP bom12s16-in-f14.1e100.net > localhost.localdomain: ICMP echo reply, id 1, seq 2, length 64
14:17:27.738099 IP localhost.localdomain > bom12s16-in-f14.1e100.net: ICMP echo request, id 1, seq 3, length 64
14:17:27.772636 IP bom12s16-in-f14.1e100.net > localhost.localdomain: ICMP echo reply, id 1, seq 3, length 64
```

**Explanation:**

* ICMP **Echo Requests** sent from VM to Google.
* ICMP **Echo Replies** received.
* Shows **network connectivity** and **latency**.

---

### 3. HTTP GET Request (Python Server on VM)

**Command run on VM:**

```
python3 -m http.server 8080
```

**Access from host browser:** `http://127.0.0.1:8080`
**Observed in tcpdump:**

```
14:18:05.635741 IP 192.168.0.101.21820 > localhost.localdomain.webcache: Flags [S], seq 1508757535
14:18:05.635908 IP localhost.localdomain.webcache > 192.168.0.101.21820: Flags [S.], seq 3726730745, ack 1508757536
14:18:05.636904 IP 192.168.0.101.21820 > localhost.localdomain.webcache: Flags [.], ack 1
14:18:05.636905 IP 192.168.0.101.21820 > localhost.localdomain.webcache: Flags [P.], seq 1:369, ack 1: HTTP: GET /
14:18:05.637165 IP localhost.localdomain.webcache > 192.168.0.101.21820: Flags [.], ack 369
14:18:05.640246 IP localhost.localdomain.webcache > 192.168.0.101.21820: Flags [P.], seq 1:157, ack 369: HTTP: HTTP/1.0 200 OK
14:18:05.640436 IP localhost.localdomain.webcache > 192.168.0.101.21820: Flags [.], seq 157:1617, ack 369: HTTP
14:18:05.640577 IP localhost.localdomain.webcache > 192.168.0.101.21820: Flags [FP.], seq 1617:2081, ack 369: HTTP
14:18:05.641117 IP 192.168.0.101.21820 > localhost.localdomain.webcache: Flags [F.], seq 369, ack 2082
14:18:05.641136 IP localhost.localdomain.webcache > 192.168.0.101.21820: Flags [.], ack 370
```

**Explanation:**

* Host initiates **TCP connection** (SYN → SYN-ACK → ACK).
* Browser sends **HTTP GET request**, server responds with **HTTP 200 OK**.
* Shows **host ↔ VM communication via NAT** and **TCP packet flow**.

---

### 4. Key Takeaways

* DNS resolves **domain names → IP addresses**.
* ICMP shows **connectivity & latency**.
* HTTP demonstrates **host ↔ VM communication** and **TCP handshake + data flow**.
* Reinforces core networking concepts: **IP addressing, packet flow, DNS, TCP/HTTP, and host-VM interaction**.
