
# Lab 3 — Router and Gateway Configuration

## Overview

In this lab, I used Cisco Packet Tracer to connect two separate LANs using a Cisco 2911 router. I configured router interfaces, assigned IP addresses and default gateways to PCs, and tested communication between the two networks.

I also practiced troubleshooting by intentionally disabling a router interface and checking the results of a ping test.

## Lab Objectives

- Connect two separate LANs using a router.
- Configure router interfaces using Cisco IOS commands.
- Assign IP addresses, subnet masks, and default gateways.
- Test communication between devices using ping.
- Practice troubleshooting a failed network connection.

## Devices Used

| Device | Quantity |
|---|---:|
| Cisco 2911 Router | 1 |
| Cisco 2960 Switch | 2 |
| PCs | 4 |
| Copper Straight-Through Cables | 6 |

## Network Topology

The network was divided into two LANs connected by Router Test1.

- LAN 1: PC0 and PC1 connect to Switch0, which connects to router interface G0/0.
- LAN 2: PC2 and PC3 connect to Switch1, which connects to router interface G0/1.

![Completed network topology](./topology.png)

## IP Addressing

| Device | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|
| PC0 | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC1 | 192.168.1.11 | 255.255.255.0 | 192.168.1.1 |
| Router G0/0 | 192.168.1.1 | 255.255.255.0 | N/A |
| Router G0/1 | 192.168.2.1 | 255.255.255.0 | N/A |
| PC2 | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |
| PC3 | 192.168.2.11 | 255.255.255.0 | 192.168.2.1 |

## Router Configuration

The router was named Test1 and configured with an IP address on each GigabitEthernet interface.

```text
enable
configure terminal
hostname Test1
interface gigabitEthernet 0/0
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface gigabitEthernet 0/1
ip address 192.168.2.1 255.255.255.0
no shutdown
end
show ip interface brief
```

## Highlighted Learning Points

### 1. Understanding Cisco CLI Modes

The router prompt tells me which mode I am currently in.

| Router Prompt | Mode | Purpose |
|---|---|---|
| `Test1>` | User EXEC | Basic access to the router |
| `Test1#` | Privileged EXEC | Run show commands and enter configuration mode |
| `Test1(config)#` | Global Configuration | Make global configuration changes |
| `Test1(config-if)#` | Interface Configuration | Configure a selected interface |

Important reminder: I use `configure terminal` when I am at `Test1#` and want to make configuration changes. If I am already in configuration mode, I do not need to enter it again. The `end` command returns me to privileged EXEC mode.

### 2. Reading Ping Results Correctly

When testing a connection, I learned that seeing messages appear on the screen does not automatically mean the ping was successful.

**The ping results are where I verify whether communication is working.**

- Successful communication: Replies from the destination containing bytes, time, and TTL indicate that the destination responded

- The third octet identifies the network, while the fourth octet indentifies a device within that network.
