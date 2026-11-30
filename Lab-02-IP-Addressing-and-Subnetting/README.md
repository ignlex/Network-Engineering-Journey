# 🌐 Lab 2 — IP Addressing and Subnetting

> **My Network Engineering Journey | Beginner Lab**

---

## 📌 Overview

In this lab, I divided the `192.168.10.0/24` network into smaller `/26` subnetworks using Cisco Packet Tracer.

The network was designed for three departments: IT, Sales, and Human Resources. Each department was assigned its own subnet with two PCs connected through a Cisco 2960 switch.

## 🎯 Objective

- Understand IPv4 subnetting.
- Learn how CIDR notation works.
- Identify network and broadcast addresses.
- Calculate usable host ranges.
- Assign static IP addresses.
- Test connectivity within separate subnets.

## 🖥️ Devices Used

| Device | Quantity |
|:---|:---:|
| Cisco 2960 Switch | 3 |
| PCs | 6 |
| Copper Straight-Through Cables | 6 |

## 🗺️ Network Topology

![Lab 2 Network Topology](topology.png)

## 🔢 Subnetting Information

| Department | Network Address | Subnet Mask | Broadcast Address |
|:---|:---|:---|:---|
| IT | 192.168.10.0/26 | 255.255.255.192 | 192.168.10.63 |
| Sales | 192.168.10.64/26 | 255.255.255.192 | 192.168.10.127 |
| HR | 192.168.10.128/26 | 255.255.255.192 | 192.168.10.191 |

Each subnet provides 62 usable host addresses.

## 💻 IP Addressing Table

| Device | IP Address | Subnet Mask |
|:---|:---|:---|
| PC0 | 192.168.10.10 | 255.255.255.192 |
| PC1 | 192.168.10.11 | 255.255.255.192 |
| PC2 | 192.168.10.70 | 255.255.255.192 |
| PC3 | 192.168.10.71 | 255.255.255.192 |
| PC4 | 192.168.10.130 | 255.255.255.192 |
| PC5 | 192.168.10.131 | 255.255.255.192 |

## ⚙️ Configuration & Testing

Connectivity was tested using the `ping` command.

Example:

```bash
ping 192.168.10.11
```

PCs within the same subnet were able to communicate successfully.

Communication between different subnets failed as expected because no router was configured.

## 📚 Key Concepts Learned

- IPv4 addressing
- CIDR notation
- `/26` subnet masks
- Network addresses
- Broadcast addresses
- Usable host ranges
- Subnet separation
- Basic network troubleshooting

## 💡 Reflection

This lab helped me understand how a larger network can be divided into smaller subnetworks. I learned how to calculate network ranges and assign IP addresses based on subnet boundaries.

I also learned that devices in separate IP networks require routing in order to communicate.

The IP address and subnet mask work together to determine which network a device belongs to. You cannot determine that from the third octet alone.


## Practice Review: Identifying the Same Network

### Rules to Remember

- An IP address and subnet mask work together to identify a device's network.
- Devices with the same network address and subnet mask belong to the same IP subnet.
- Matching third octets alone do not guarantee that devices share a subnet.
- With a `/24` mask (`255.255.255.0`), compare the first three octets.
- With a `/26` mask (`255.255.255.192`), the fourth octet is divided into blocks of 64 addresses.

For a `/26` subnet, calculate the block size:

`256 - 192 = 64`

| Subnet | Address Range |
|---|---|
| 192.168.10.0/26 | .0–.63 |
| 192.168.10.64/26 | .64–.127 |
| 192.168.10.128/26 | .128–.191 |
| 192.168.10.192/26 | .192–.255 |

### Practice Test

Determine whether each pair of devices belongs to the same network or different networks.

| # | Device A | Device B | Subnet Mask |
|---|---|---|---|
| 1 | 192.168.1.10 | 192.168.1.50 | 255.255.255.0 |
| 2 | 192.168.10.20 | 192.168.10.70 | 255.255.255.192 |
| 3 | 192.168.10.70 | 192.168.10.100 | 255.255.255.192 |
| 4 | 192.168.1.10 | 192.168.2.10 | 255.255.255.0 |

### Answer Key

| # | Answer | Explanation |
|---|---|---|
| 1 | Same | Both are in 192.168.1.0/24. |
| 2 | Different | .20 is in the .0/26 subnet; .70 is in the .64/26 subnet. |
| 3 | Same | Both are in 192.168.10.64/26. |
| 4 | Different | The network addresses are 192.168.1.0/24 and 192.168.2.0/24. |

**Key takeaway:** Always use the subnet mask to identify the network address before deciding whether two devices share the same subnet.


## 📁 Project Files

| File | Description |
|:---|:---|
| `Lab-02-IP-Addressing-and-Subnetting.pkt` | Packet Tracer network simulation |
| `topology.png` | Screenshot of the network topology |
| `README.md` | Lab documentation |

---

**Progress:** Lab 2 Completed ✅
