# Lab 5 — Inter-VLAN Routing (Router-on-a-Stick)

## Objective

The objective of this lab was to learn how to configure Inter-VLAN Routing using Cisco Packet Tracer.

In Lab 4, I learned how to create VLANs and separate devices into different logical networks. However, devices belonging to different VLANs could not communicate with each other.

In this lab, I introduced a router and configured it to allow communication between VLAN 10 (IT) and VLAN 20 (Sales).

I also learned about trunk ports, router subinterfaces, and default gateways.

---

## 1. Network Topology

I started with my previous Lab 4 topology and added a Cisco 2911 router.

The network consisted of:

- 1 Cisco 2911 router (Test1)
- 1 Cisco 2960 switch (SW1)
- 4 PCs
- 5 Copper Straight-Through cables

The router was connected to the switch through GigabitEthernet0/0 on the router and FastEthernet0/5 on the switch.

### Network Diagram

![Lab 5 Network Topology](./topology.png)

### IP Address Configuration

I kept the same IP addresses from Lab 4 and added default gateways for each PC.

| Device | VLAN | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| PC0 | VLAN 10 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC1 | VLAN 10 | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| PC2 | VLAN 20 | 192.168.20.10 | 255.255.255.0 | 192.168.20.1 |
| PC3 | VLAN 20 | 192.168.20.11 | 255.255.255.0 | 192.168.20.1 |

### Understanding Default Gateways

One important thing I learned during this lab is that devices within the same VLAN and IP network normally share the same default gateway.

For example:

- PC0 and PC1 both use `192.168.10.1` because they belong to VLAN 10.
- PC2 and PC3 both use `192.168.20.1` because they belong to VLAN 20.

Each PC has its own IP address, but they share the gateway assigned to their network.

The default gateway is the address a device uses when it needs to communicate with another network.

---

## 2. Configuring the Switch Trunk Port

Before configuring the router, I needed to configure the switch port connected to it.

I used the following commands:

```text
enable
configure terminal
interface fastEthernet 0/5
switchport mode trunk
exit
```

### Understanding Access Ports and Trunk Ports

- An access port normally belongs to one VLAN.
- A trunk port can carry traffic from multiple VLANs.

This is important because our router needs to communicate with both VLAN 10 and VLAN 20 through one physical connection.

Instead of needing a separate physical connection for each VLAN, the trunk allows both VLANs to share the connection between the switch and router.

---

## 3. Configuring the Router

Next, I configured the router interface connected to the switch.

I used:

```text
enable
configure terminal
interface gigabitEthernet 0/0
no shutdown
exit
```

The `no shutdown` command enables the physical router interface so it can communicate with the switch.

### Creating the VLAN 10 Subinterface

I created the first router subinterface for VLAN 10 using:

```text
interface gigabitEthernet 0/0.10
encapsulation dot1Q 10
ip address 192.168.10.1 255.255.255.0
exit
```

### Understanding the Commands

- `interface gigabitEthernet 0/0.10` creates the logical subinterface for VLAN 10.
- `encapsulation dot1Q 10` associates the subinterface with VLAN 10.
- `ip address 192.168.10.1 255.255.255.0` assigns the default gateway for VLAN 10.

### Creating the VLAN 20 Subinterface

Next, I created the second subinterface for VLAN 20:

```text
interface gigabitEthernet 0/0.20
encapsulation dot1Q 20
ip address 192.168.20.1 255.255.255.0
exit
```

### Understanding the Commands

- `interface gigabitEthernet 0/0.20` creates the logical subinterface for VLAN 20.
- `encapsulation dot1Q 20` associates the subinterface with VLAN 20.
- `ip address 192.168.20.1 255.255.255.0` assigns the default gateway for VLAN 20.

Both subinterfaces use the same physical router interface, but each one handles traffic for a different VLAN.

---

## 4. Verifying the Router Configuration

After configuring both subinterfaces, I used the following command to check the router interfaces:

```text
show ip interface brief
```

The output showed:

| Interface | IP Address | Status |
|---|---|---|
| GigabitEthernet0/0 | Unassigned | Up |
| GigabitEthernet0/0.10 | 192.168.10.1 | Up |
| GigabitEthernet0/0.20 | 192.168.20.1 | Up |

Both subinterfaces showed the correct IP addresses and were operational.

![Router Interface Verification](./router%20config.png)

This confirmed that the router was configured with the correct gateway addresses for both VLANs.

---

## 5. Testing Network Connectivity

After completing the configuration, I used the `ping` command to test communication between the PCs.

The purpose was to confirm that devices could communicate within their own VLAN and, more importantly, communicate with devices in different VLANs.

### Test 1 — PC0 to PC1

From PC0, I entered:

```text
ping 192.168.10.11
```

Result: Successful.

I received 4 replies out of 4 packets sent, with 0% packet loss.

This confirmed that PC0 could communicate with PC1 within VLAN 10.

### Test 2 — PC0 to PC2

Next, I entered:

```text
ping 192.168.20.10
```

The first attempt experienced an initial timeout, but after repeating the ping, all 4 packets were successfully received with 0% packet loss.

This was an important result because PC0 belongs to VLAN 10, while PC2 belongs to VLAN 20.

The successful ping confirmed that the router was allowing communication between the two VLANs.

![Connectivity Tests](./Tests.png)

### Understanding the Initial Timeout

I also learned that an initial ping can sometimes time out while ARP resolves the destination device's MAC address.

Repeating the ping helped confirm that communication was working correctly.

---

## 6. What I Learned

This lab helped me understand how multiple VLANs can communicate through a router.

Some of the most important concepts I learned include:

- **Trunk ports:** Allow multiple VLANs to communicate over one physical connection.
- **Access ports:** Normally belong to one VLAN.
- **Subinterfaces:** Allow one physical router interface to handle multiple VLANs.
- **Default gateways:** Provide devices with a way to reach other networks.
- **Inter-VLAN Routing:** Allows devices in different VLANs to communicate through a Layer 3 routing device.

One of my biggest takeaways was understanding how a router can use multiple subinterfaces to handle different VLANs through a single physical connection.

This helped me understand how networks can be organized into separate departments while still allowing communication when needed.

---

## 7. Conclusion

In this lab, I successfully configured Inter-VLAN Routing using the Router-on-a-Stick method.

I created two router subinterfaces, configured a trunk port on the switch, assigned default gateways to all four PCs, and tested communication between devices in different VLANs.

The successful ping tests confirmed that VLAN 10 and VLAN 20 could now communicate through the router.

This lab helped me build on the knowledge I gained from Labs 3 and 4 and gave me a better understanding of how switches, VLANs, and routers work together in a network.

**Lab 5 completed!**
