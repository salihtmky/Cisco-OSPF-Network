# Cisco OSPF Network Project

A network topology designed and configured using Cisco Packet Tracer.

## Project Overview

This project demonstrates a multi-router network using OSPF dynamic routing, VLSM subnetting, DNS, HTTP/HTTPS services, and SSH remote access.

## Network Topology

- 3 Cisco 2911 Routers
- 3 Cisco 2960 Switches
- 2 PCs
- 1 Server

## Technologies Used

- Cisco Packet Tracer
- OSPF (Open Shortest Path First)
- VLSM and Subnetting
- DNS
- HTTP / HTTPS
- SSH Version 2

## IP Addressing

| Device | Interface | IP Address |
|---|---|---|
| R0 | G0/0 | 10.1.0.129/26 |
| R0 | G0/1 | 209.158.12.5/30 |
| R0 | G0/2 | 209.158.12.9/30 |
| R1 | G0/0 | 192.168.3.97/27 |
| R1 | G0/1 | 209.158.12.6/30 |
| R1 | G0/2 | 209.158.12.13/30 |
| R2 | G0/0 | 172.16.10.65/28 |
| R2 | G0/1 | 209.158.12.14/30 |
| R2 | G0/2 | 209.158.12.10/30 |

## End Devices

| Device | IP Address | Default Gateway |
|---|---|---|
| PC0 | 10.1.0.130 | 10.1.0.129 |
| PC1 | 192.168.3.98 | 192.168.3.97 |
| Server0 | 172.16.10.66 | 172.16.10.65 |

## Server Configuration

- DNS record: `www.example.com`
- DNS address: `172.16.10.66`
- HTTP: Enabled
- HTTPS: Enabled

## Security

- SSH Version 2 enabled
- Local username authentication
- Telnet access disabled through VTY configuration

## Testing and Results

The following tests were performed successfully:

- Router-to-router OSPF neighbor relationships reached FULL state.
- Inter-network ping tests.
- DNS name resolution.
- Web server access using `http://www.example.com`.
- SSH remote access.
- Traceroute to the server.

## Project File

The Cisco Packet Tracer project file (`.pkt`) is available in this repository.

## Author

Salih Tümkaya

Computer Engineering Student
