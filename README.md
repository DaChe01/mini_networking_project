# Mini Networking Project – Packet Analysis (RHEL VM)

## Overview

This project demonstrates **basic networking concepts** such as DNS resolution, ICMP ping, and HTTP communication using a RHEL VM. Packet capture (`tcpdump`) is used to analyze traffic flow and understand core networking principles.

## Features

* DNS query and response analysis
* ICMP ping request and reply analysis
* HTTP GET request and response analysis
* Demonstrates TCP handshake and data transfer
* Reinforces understanding of IP addressing, packet flow, and host-VM communication

## How to Run

1. Start a Python HTTP server on your VM:

   ```bash
   python3 -m http.server 8080
   ```
2. Capture packets using tcpdump:

   ```bash
   sudo tcpdump -i <interface> -w demo.pcap
   ```
3. Access server from host browser:

   ```
   http://<vm-ip>:8080
   ```
4. Analyze captured packets for DNS, ICMP, and HTTP.

## Observations

* DNS queries resolved `google.com` to IPv4 & IPv6 addresses
* ICMP showed connectivity and latency to Google
* HTTP GET request demonstrated host ↔ VM TCP communication

## Files

* `mini_networking_project.md` – detailed packet analysis

## Outcome

This mini project builds a **strong foundation in networking**, preparing for practical demos and real-world scenarios.
