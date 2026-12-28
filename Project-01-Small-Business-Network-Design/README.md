# Project 1 — Small Business Network Design

## Project Overview

For this project, I designed and configured a small business network using Cisco Packet Tracer. The goal was to create a network that separates different departments using VLANs while still allowing devices from different departments to communicate with each other.

The network includes three departments: IT, HR, and Sales. Each department has its own VLAN and IP address range. A router was configured to allow communication between the separate VLANs.

This project allowed me to apply the networking concepts I learned in my first five labs to a more realistic business network.

## Network Topology

![Small Business Network Topology](topology.png)

The network was built using:

- 1 Cisco 2901 Router
- 1 Cisco 2960 Switch
- 1 Server
- 5 PCs
- 3 Department VLANs

The switch connects the department devices, while the router allows communication between the different VLANs.

## VLAN and IP Addressing Plan

Each department was assigned its own VLAN and `/24` network.

| Department | VLAN ID | Network Address | Subnet Mask | Default Gateway |
|---|---:|---|---|---|
| IT | 10 | `192.168.1.0/24` | `255.255.255.0` | `192.168.1.1` |
| HR | 20 | `192.168.2.0/24` | `255.255.255.0` | `192.168.2.1` |
| Sales | 30 | `192.168.3.0/24` | `255.255.255.0` | `192.168.3.1` |

Each VLAN has its own network, which helps separate department traffic.

A `/24` subnet provides 254 usable IP addresses. The `.0` address identifies the network, while `.255` is the broadcast address. Usable device addresses range from `.1` through `.254`.

## VLAN Configuration and Network Segmentation

I used VLANs to separate the three departments:

- VLAN 10 — IT
- VLAN 20 — HR
- VLAN 30 — Sales

Each department's devices were assigned to the appropriate VLAN through the switch.

VLANs allow multiple departments to share the same physical switch while keeping their network traffic logically separated.

## Default Gateway Configuration

For this project, I chose to manually enter each PC's IP address, subnet mask, and default gateway.

I used this approach to strengthen my understanding of IP addressing and how devices communicate with networks outside their own subnet.

Each department has its own default gateway:

- IT devices use `192.168.1.1`.
- HR devices use `192.168.2.1`.
- Sales devices use `192.168.3.1`.

Devices within the same VLAN share the same default gateway because they belong to the same subnet. Each device still has its own unique IP address.

## Inter-VLAN Routing

After separating the departments into VLANs, I configured the network to allow communication between them.

Without inter-VLAN routing, devices in different VLANs would remain separated and would not be able to communicate directly.

The router provides a way for traffic to move between the three department networks.

## Connectivity Testing

I used the ping command to test communication between devices in different departments.

### Test 1 — IT to Sales

![IT to Sales Ping Test](ping%20works%201.png)

I tested connectivity from the IT department to a Sales department device at `192.168.3.11`.

Results:
- Packets sent: 4
- Packets received: 3
- Packet loss: 25%

The first request timed out, but the following three requests received successful replies. This demonstrates that communication between the IT and Sales networks was working after the initial timeout.

### Test 2 — HR to IT

![HR to IT Ping Test](ping%20works%202.png)

I also tested connectivity from the HR department to an IT department device at `192.168.1.10`.

Results:
- Packets sent: 4
- Packets received: 4
- Packet loss: 0%

All four requests received successful replies, confirming communication between the HR and IT networks.

## What I Learned

Through this project, I gained practical experience with:

- Creating and organizing VLANs for different departments.
- Assigning IP address ranges to separate networks.
- Understanding how subnet masks determine network boundaries.
- Configuring default gateways for individual devices.
- Understanding how routers allow communication between VLANs.
- Testing network connectivity using the ping command.
- Troubleshooting connectivity issues and interpreting ping results.

## Project Files

- `Project-01-Small-Business-Network-Design.pkt` — Cisco Packet Tracer project file.
- `topology.png` — Network topology.
- `IT-to-Sales-Ping.png` — IT-to-Sales connectivity test.
- `HR-to-IT-Ping.png` — HR-to-IT connectivity test.

## Conclusion

This project gave me the opportunity to apply the networking concepts from my previous labs in a small business network environment.

I successfully created three separate department VLANs and configured the network to allow communication between them. The connectivity tests provided evidence that devices across different departments could communicate.

This was my first independent networking project, and it helped me better understand how VLANs, IP addressing, default gateways, and inter-VLAN routing work together in a business network.
