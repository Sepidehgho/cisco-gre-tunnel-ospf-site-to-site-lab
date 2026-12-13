# cisco-gre-tunnel-ospf-site-to-site-lab
Cisco Packet Tracer lab demonstrating site-to-site connectivity using GRE tunneling, OSPF dynamic routing, and traffic encapsulation across a simulated service provider network.
# Cisco GRE Tunnel & OSPF Site-to-Site Connectivity Lab

## Project Overview

This project demonstrates how to establish site-to-site connectivity between a headquarters network and a remote branch using **GRE (Generic Routing Encapsulation)** and **OSPF (Open Shortest Path First)**.

The lab was built in Cisco Packet Tracer and simulates two enterprise edge routers communicating across a service provider network.

A GRE tunnel creates a logical point-to-point connection between the two sites, while OSPF dynamically exchanges routing information across that tunnel.

## Network Topology

```text
      Headquarters                            Branch Office
      10.10.10.0/24                           10.10.20.0/24
            |                                       |
         HQ-CE1                                  BR-CE2
            |                                       |
     100.100.100.1                           200.200.200.1
            |                                       |
            +-------------- SP-PE ------------------+
            |                                       |
     Tunnel1: 172.16.16.1                 Tunnel1: 172.16.16.2
            +=========== GRE Tunnel ===============+
                          OSPF
```

### Devices

- HQ-CE1: Headquarters customer edge router
- BR-CE2: Branch customer edge router
- SP-PE: Simulated service provider router
- Internal LAN devices at both sites

## IP Addressing Scheme

| Device | Interface | IP Address |
|---|---|---|
| HQ-CE1 | GigabitEthernet0/0/0 | 10.10.10.1/24 |
| HQ-CE1 | GigabitEthernet0/0/1 | 100.100.100.1/30 |
| HQ-CE1 | Tunnel1 | 172.16.16.1/24 |
| SP-PE | Interface toward HQ | 100.100.100.2/30 |
| SP-PE | Interface toward Branch | 200.200.200.2/30 |
| BR-CE2 | GigabitEthernet0/0/0 | 10.10.20.1/24 |
| BR-CE2 | GigabitEthernet0/0/1 | 200.200.200.1/30 |
| BR-CE2 | Tunnel1 | 172.16.16.2/24 |

## Project Objectives

1. Configure IPv4 connectivity between enterprise routers and the service provider.
2. Establish a GRE tunnel between headquarters and the branch.
3. Configure tunnel source and destination addresses.
4. Enable OSPF over the GRE tunnel.
5. Advertise internal LAN networks through OSPF.
6. Verify neighbor adjacencies and dynamically learned routes.
7. Troubleshoot tunnel addressing and connectivity issues.

## Step 1: Configure Underlay Routing

Each customer edge router requires a route to the remote router's external IP address.

### HQ-CE1

```cisco
ip route 0.0.0.0 0.0.0.0 100.100.100.2
```

### BR-CE2

```cisco
ip route 0.0.0.0 0.0.0.0 200.200.200.2
```

These default routes direct unknown traffic toward the service provider.

**Important:** The service provider must also have reachability to both external router addresses.

## Step 2: Configure GRE Tunnel

### Headquarters Router — HQ-CE1

```cisco
configure terminal

interface Tunnel1
 ip address 172.16.16.1 255.255.255.0
 tunnel source GigabitEthernet0/0/1
 tunnel destination 200.200.200.1
 tunnel mode gre ip
 no shutdown

end
```

### Branch Router — BR-CE2

```cisco
configure terminal

interface Tunnel1
 ip address 172.16.16.2 255.255.255.0
 tunnel source GigabitEthernet0/0/1
 tunnel destination 100.100.100.1
 tunnel mode gre ip
 no shutdown

end
```

The GRE tunnel provides a logical connection between the two edge routers.

GRE encapsulates packets but does not encrypt them. An additional security technology, such as IPsec, is required when confidentiality is needed.

## Step 3: Configure OSPF over GRE

The following example uses OSPF process 1 and Area 0.

### HQ-CE1

```cisco
configure terminal

router ospf 1
 router-id 1.1.1.1
 network 10.10.10.0 0.0.0.255 area 0
 network 172.16.16.0 0.0.0.255 area 0

end
```

### BR-CE2

```cisco
configure terminal

router ospf 1
 router-id 2.2.2.2
 network 10.10.20.0 0.0.0.255 area 0
 network 172.16.16.0 0.0.0.255 area 0

end
```

**Note:** This is a reproducible single-area OSPF example. Confirm the Router IDs and OSPF areas against the final Packet Tracer configuration before publishing.

The tunnel allows OSPF Hello packets and routing information to travel between the customer edge routers.

## Step 4: Verification

### Verify Tunnel Status

```cisco
show ip interface brief
```

Observed on HQ-CE1:

```text
Tunnel1   172.16.16.1   up   up
```

### Verify OSPF Neighbors

```cisco
show ip ospf neighbor
```

Observed on BR-CE2:

```text
Neighbor ID   State       Address        Interface
1.1.1.1       FULL/-      172.16.16.1    Tunnel1
```

This confirms that the OSPF adjacency was successfully established over the GRE tunnel.

### Verify OSPF Routes

```cisco
show ip route
```

Observed on BR-CE2:

```text
O 10.10.10.0/24 [110/1001]
  via 172.16.16.1, Tunnel1
```

This confirms that the branch router dynamically learned the headquarters LAN through OSPF.

### Connectivity Tests

```cisco
ping 200.200.200.1
ping 172.16.16.2
show ip route ospf
show interfaces Tunnel1
```

These commands help verify underlay reachability, tunnel communication, and dynamic route learning.

End-to-end connectivity between LAN hosts should also be tested and documented separately.

## Troubleshooting Experience

During this lab, the GRE tunnel initially failed to provide connectivity between the tunnel endpoints.

The problem was caused by an incorrect IPv4 address on the branch router's tunnel interface.

Incorrect configuration:

```text
176.16.16.2/24
```

Correct configuration:

```text
172.16.16.2/24
```

After correcting the address, tunnel connectivity was restored.

### Key Lesson

An interface reporting `up/up` does not automatically guarantee successful end-to-end connectivity.

Always verify:

- Tunnel IP addressing
- Tunnel source and destination
- Underlay routing
- OSPF neighbor status
- Routing table entries
- Return-path connectivity

## GRE vs OSPF

| Technology | Purpose |
|---|---|
| GRE | Encapsulates packets across an IP network |
| OSPF | Dynamically discovers routes |
| Static/default routes | Provide initial underlay reachability |
| Tunnel interface | Logical connection between routers |

GRE establishes the logical path, while OSPF exchanges the routing information required to reach networks at each site.

## Skills Demonstrated

- GRE tunnel configuration
- Site-to-site network connectivity
- Cisco IOS configuration
- Dynamic routing using OSPF
- Underlay and overlay networking
- OSPF neighbor verification
- Routing table analysis
- Network troubleshooting

## Tools and Technologies

- Cisco Packet Tracer
- Cisco IOS
- GRE
- OSPFv2
- IPv4
- Static and default routing

## Repository Structure

```text
cisco-gre-tunnel-ospf-site-to-site-lab/
├── README.md
├── gre-ospf-site-to-site.pkt
└── images/
    └── topology.png
```

## Conclusion

This project demonstrates how GRE and OSPF can work together to connect geographically separated enterprise networks across a simulated service provider infrastructure.

The lab provided practical experience in tunnel configuration, dynamic routing, interface verification, and troubleshooting.

It also reinforced a fundamental networking principle: successful tunnel establishment and successful routing must be verified independently.
