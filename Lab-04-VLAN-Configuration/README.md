# Lab 4 — Introduction to VLANs

## Objective

The objective of this lab was to learn how to create and configure VLANs (Virtual Local Area Networks) using Cisco Packet Tracer.

I wanted to understand how multiple devices can connect to the same physical switch while being separated into different logical networks.

For this lab, I created two VLANs:
- **VLAN 10 — IT**
- **VLAN 20 — Sales**

I also tested communication between devices to understand how VLANs affect network connectivity.

---

## 1. Network Topology

I started by creating a network using:
- 1 Cisco 2960 switch
- 4 PCs
- 4 Copper Straight-Through cables

Each PC was connected to the switch using a different FastEthernet port.

### IP Address Configuration

| Device | VLAN | IP Address | Subnet Mask |
|---|---|---|---|
| PC0 | VLAN 10 | 192.168.10.10 | 255.255.255.0 |
| PC1 | VLAN 10 | 192.168.10.11 | 255.255.255.0 |
| PC2 | VLAN 20 | 192.168.20.10 | 255.255.255.0 |
| PC3 | VLAN 20 | 192.168.20.11 | 255.255.255.0 |

I left the default gateway fields blank because this lab did not include a router.

![Lab 4 Network Topology](./Lab-04-VLAN-Configuration.png)

---

## 2. Creating the VLANs

After building the topology and assigning IP addresses, I opened the switch CLI and created two VLANs.

I used the following commands:

```text
enable
configure terminal
vlan 10
name IT
exit
vlan 20
name Sales
exit
```

### Understanding the Commands

- `vlan 10` creates VLAN 10.
- `name IT` gives VLAN 10 the name IT.
- `vlan 20` creates VLAN 20.
- `name Sales` gives VLAN 20 the name Sales.

These commands allowed me to create two separate VLANs on the same physical switch.

---

## 3. Assigning Switch Ports

After creating the VLANs, I needed to assign the correct switch ports to each VLAN.

### Assigning PC0 and PC1 to VLAN 10

```text
interface range fastEthernet 0/1-2
switchport mode access
switchport access vlan 10
exit
```

This assigned FastEthernet ports 0/1 and 0/2 to VLAN 10 (IT).

### Assigning PC2 and PC3 to VLAN 20

```text
interface range fastEthernet 0/3-4
switchport mode access
switchport access vlan 20
exit
```

This assigned FastEthernet ports 0/3 and 0/4 to VLAN 20 (Sales).

---

## 4. Verifying the VLAN Configuration

Once I finished assigning the ports, I used the following command to verify my configuration:

```text
end
show vlan brief
```

This command displayed the VLANs currently configured on the switch, their status, and the ports assigned to them.

My results showed:

| VLAN | Name | Status | Assigned Ports |
|---|---|---|---|
| 10 | IT | Active | Fa0/1, Fa0/2 |
| 20 | Sales | Active | Fa0/3, Fa0/4 |

Both VLANs were active, and all four switch ports were assigned correctly.

![VLAN Configuration Results](./VLANs-active.png)

---

## 5. Testing Network Connectivity

After verifying the VLAN configuration, I tested communication between the PCs using the `ping` command.

The purpose was to confirm that devices within the same VLAN could communicate, while devices in different VLANs could not communicate without routing.

### Test 1 — Testing from VLAN 10

From PC0 (192.168.10.10), I performed two ping tests.

**First test:** Ping PC2 (192.168.20.10), which belongs to VLAN 20.

Result: Failed.

**Second test:** Ping PC1 (192.168.10.11), which belongs to VLAN 10.

Result: Successful.

The first test failed because PC0 and PC2 belong to different VLANs and different IP networks. The second test succeeded because both PCs belong to the same VLAN and IP network.

![Test 1 - VLAN 10 Connectivity](./Test-1.png)

### Test 2 — Testing from VLAN 20

From PC2 (192.168.20.10), I performed two more ping tests.

**First test:** Ping PC3 (192.168.20.11), which belongs to VLAN 20.

Result: Successful.

**Second test:** Ping PC1 (192.168.10.11), which belongs to VLAN 10.

Result: Failed.

This confirmed the same behavior from the other VLAN. Devices within VLAN 20 could communicate, but communication with VLAN 10 was unsuccessful.

![Test 2 - VLAN 20 Connectivity](./Test-2.png)

---

## 6. What I Learned

During this lab, I learned that VLANs allow us to separate devices into different logical networks without needing separate physical switches.

Some of the most important things I learned include:

- A VLAN creates a separate logical network on a switch.
- Multiple VLANs can exist on the same physical switch.
- Switch ports must be assigned to the correct VLAN.
- Devices within the same VLAN and IP network can communicate without a router.
- Devices in different VLANs require a Layer 3 routing device to communicate with each other.

One important thing I learned is that connecting two devices to the same switch does not automatically mean they can communicate with each other. Their VLAN assignments and IP network configurations also matter.

---

## 7. Conclusion

This lab helped me understand how VLANs are used to organize and separate networks.

I successfully created VLAN 10 (IT) and VLAN 20 (Sales), assigned the correct switch ports, and verified the configuration using `show vlan brief`.

I also successfully tested connectivity and confirmed that devices within the same VLAN could communicate, while devices in different VLANs could not communicate without routing.

This was my first experience configuring VLANs, and it helped me better understand how switches can manage multiple departments or networks within the same organization.

**Lab 4 completed!**
