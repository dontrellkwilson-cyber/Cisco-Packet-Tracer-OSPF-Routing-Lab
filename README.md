# Cisco Packet Tracer OSPF Routing Lab

This Cisco Packet Tracer lab demonstrates how Open Shortest Path First (OSPF) can dynamically exchange routing information between two Cisco routers.

The network contains two separate LANs connected through a router-to-router link. Before OSPF was configured, each router only knew about its directly connected networks, preventing PC1 and PC2 from communicating. After OSPF was enabled, both routers learned the remote LAN routes and established successful end-to-end communication.

## Lab Objectives

- Build a network containing two routers, two switches, and two computers.
- Configure IPv4 addressing on the routers and end devices.
- Verify directly connected routes.
- Configure OSPF on both routers.
- Advertise the connected networks into OSPF Area 1.
- Establish an OSPF neighbor relationship.
- Verify dynamically learned OSPF routes.
- Test communication between devices on separate LANs.

## Network Topology

The network contains:

- Two Cisco 2901 routers named **NY** and **LA**
- Two Cisco 2960 Layer 2 switches
- Two computers named **PC1** and **PC2**
- Two separate LANs
- One router-to-router connection

<p align="center">
  <img width="830" height="505" alt="Cisco Packet Tracer OSPF network topology" src="https://github.com/user-attachments/assets/902d79ab-bbd5-4097-b316-60c78f6f58ea" />
</p>

## IP Addressing Table

| Device | Interface | IP Address | Subnet Mask | Default Gateway |
|---|---|---|---|---|
| NY Router | GigabitEthernet0/1 | 192.168.10.1 | 255.255.255.0 | N/A |
| NY Router | GigabitEthernet0/0 | 192.168.20.1 | 255.255.255.0 | N/A |
| LA Router | GigabitEthernet0/0 | 192.168.20.2 | 255.255.255.0 | N/A |
| LA Router | GigabitEthernet0/1 | 192.168.30.1 | 255.255.255.0 | N/A |
| PC1 | FastEthernet0 | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| PC2 | FastEthernet0 | 192.168.30.10 | 255.255.255.0 | 192.168.30.1 |

## Initial Connectivity Limitation

Before OSPF was configured:

- PC1 could communicate with the NY router.
- PC2 could communicate with the LA router.
- The NY router only knew about the `192.168.10.0/24` and `192.168.20.0/24` networks.
- The LA router only knew about the `192.168.20.0/24` and `192.168.30.0/24` networks.
- PC1 could not communicate with PC2.
- The routers did not have routes to the remote LANs.

<table>
  <tr>
    <td align="center">
      <img width="614" height="625" alt="NY router routing table before OSPF" src="https://github.com/user-attachments/assets/d7ebbdac-5b60-4339-9743-7c89c11d20b8" />
    </td>
    <td align="center">
      <img width="618" height="624" alt="LA router routing table before OSPF" src="https://github.com/user-attachments/assets/28cf8b88-298c-4f7c-a1e7-705179d1fcfc" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>NY Router Before OSPF</strong></td>
    <td align="center"><strong>LA Router Before OSPF</strong></td>
  </tr>
</table>

## OSPF Configuration

OSPF process ID **1** was configured on both routers.

The process ID identifies the local OSPF routing process. The routers were configured to advertise their connected networks into **OSPF Area 1**.

The wildcard mask `0.0.0.255` corresponds to a `/24` subnet mask.

### NY Router Configuration

```console
enable
configure terminal

router ospf 1
network 192.168.10.0 0.0.0.255 area 1
network 192.168.20.0 0.0.0.255 area 1

end
```

### LA Router Configuration

```console
enable
configure terminal

router ospf 1
network 192.168.20.0 0.0.0.255 area 1
network 192.168.30.0 0.0.0.255 area 1

end
```

The `network` commands enable OSPF on matching router interfaces and advertise those networks into Area 1.

## OSPF Neighbor Establishment

After OSPF was enabled on both routers, the NY and LA routers established an OSPF neighbor relationship through the `192.168.20.0/24` router-to-router network.

The routers exchanged link-state information and learned routes to the remote LANs. The appearance of OSPF routes in the routing tables confirmed that routing information was successfully exchanged.

The following command can be used to directly verify the neighbor relationship:

```console
show ip ospf neighbor
```

<table>
  <tr>
    <td align="center">
      <img width="606" height="627" alt="NY router OSPF configuration and learned route" src="https://github.com/user-attachments/assets/f45e8f5a-7338-42e2-be44-4c697a842110" />
    </td>
    <td align="center">
      <img width="605" height="624" alt="LA router OSPF configuration and learned route" src="https://github.com/user-attachments/assets/946384e7-334c-4a72-8295-3367ee6fd4f8" />
    </td>
  </tr>
  <tr>
    <td align="center"><strong>NY Router OSPF Configuration</strong></td>
    <td align="center"><strong>LA Router OSPF Configuration</strong></td>
  </tr>
</table>

## Routing Table Verification

The following command was used on both routers to verify their routing tables:

```console
show ip route
```

Routes learned through OSPF are identified by the letter `O`.

### New York Router Routing Table

| Route Type | Destination Network | Next Hop | Exit Interface |
|---|---|---|---|
| Connected | 192.168.10.0/24 | Directly connected | GigabitEthernet0/1 |
| Connected | 192.168.20.0/24 | Directly connected | GigabitEthernet0/0 |
| OSPF | 192.168.30.0/24 | 192.168.20.2 | GigabitEthernet0/0 |

The NY router dynamically learned the `192.168.30.0/24` network from the LA router.

### Los Angeles Router Routing Table

| Route Type | Destination Network | Next Hop | Exit Interface |
|---|---|---|---|
| Connected | 192.168.20.0/24 | Directly connected | GigabitEthernet0/0 |
| Connected | 192.168.30.0/24 | Directly connected | GigabitEthernet0/1 |
| OSPF | 192.168.10.0/24 | 192.168.20.1 | GigabitEthernet0/0 |

The LA router dynamically learned the `192.168.10.0/24` network from the NY router.

## Connectivity Testing

A ping test was performed from PC1 to PC2 using the following command:

```console
ping 192.168.30.10
```

PC2 successfully returned ICMP echo replies.

Although the test was initiated from PC1, the replies confirmed bidirectional communication. PC2 received the echo requests and successfully returned echo replies to PC1.

The successful test confirmed that:

- PC1 could reach PC2.
- Traffic could travel across both routers.
- OSPF was exchanging routing information correctly.
- The routers had routes to both LANs.
- End-to-end communication was established.

<p align="center">
  <img width="656" height="675" alt="Successful ping from PC1 to PC2 after OSPF configuration" src="https://github.com/user-attachments/assets/b96840e7-f47b-48b5-9725-48c28796ae3f" />
</p>

## OSPF Characteristics

OSPF is a link-state dynamic routing protocol that builds a database of network topology information.

Important OSPF characteristics include:

- Uses a link-state database.
- Uses cost as its routing metric.
- Calculates routes using interface bandwidth.
- Supports multiple routing areas.
- Provides fast network convergence.
- Scales better than the Routing Information Protocol.
- Sends link-state updates when network changes occur instead of periodically sending the entire routing table.

## OSPF Compared to RIP

| Feature | OSPF | RIP |
|---|---|---|
| Protocol Type | Link-state | Distance-vector |
| Routing Metric | Cost | Hop count |
| Maximum Hop Count | No 15-hop limitation | 15 hops |
| Convergence | Faster | Slower |
| Scalability | Better for larger networks | Better for small networks |
| Routing Updates | Sends link-state updates when changes occur | Periodically sends routing updates |

## Verification Commands

The following Cisco IOS commands can be used to verify and troubleshoot OSPF:

```console
show ip route
show ip route ospf
show ip ospf
show ip ospf interface
show ip ospf neighbor
show ip ospf database
show ip protocols
show ip interface brief
```

## Results

After OSPF was configured:

- The NY and LA routers formed an OSPF neighbor relationship.
- Both routers exchanged link-state routing information.
- The NY router learned the `192.168.30.0/24` network.
- The LA router learned the `192.168.10.0/24` network.
- OSPF routes appeared in the routing tables with the letter `O`.
- PC1 successfully communicated with PC2.
- End-to-end communication between the two LANs was established.

## Skills Demonstrated

- Cisco Packet Tracer network configuration
- IPv4 addressing and subnetting
- Cisco IOS command-line configuration
- Dynamic routing configuration
- OSPF process configuration
- OSPF area configuration
- Wildcard mask configuration
- OSPF neighbor verification
- Routing-table analysis
- ICMP connectivity testing
- Basic network troubleshooting

## Tools and Technologies

- Cisco Packet Tracer
- Cisco 2901 routers
- Cisco 2960 switches
- Cisco IOS CLI
- Open Shortest Path First
- IPv4
- ICMP ping testing

## Key Takeaways

This lab demonstrated how OSPF enables routers to dynamically exchange routing information using a link-state database.

Before OSPF was enabled, each router only knew about its directly connected networks. After the routers formed an OSPF neighbor relationship, they learned the remote LAN routes and provided successful communication between PC1 and PC2.

The lab also demonstrated how OSPF uses cost as its routing metric, converges quickly, and provides better scalability than RIP.

---

## Lab Documentation

The complete lab report includes the network topology, initial connectivity limitations, OSPF configuration, routing-table verification, connectivity testing, and an overview of OSPF behavior.

📄 **[View the Cisco Packet Tracer OSPF Routing Lab](https://github.com/user-attachments/files/30030980/Cisco.Packet.Tracer.OSPF.Routing.Lab.pdf)**
