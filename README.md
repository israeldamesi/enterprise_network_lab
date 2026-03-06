# Enterprise Multi-Site Network Simulation (OSPF, EIGRP, BGP, IPsec VPN, SSL VPN)

## Overview

This project simulates a **multi-site enterprise network** built using **GNS3**. The environment models two corporate sites (Site A and Site B) connected through a simulated Internet Service Provider (ISP) network, along with a remote client environment.

The purpose of this lab is to demonstrate how modern enterprise networks integrate **internal routing protocols, perimeter security, external connectivity, and encrypted VPN communication** to enable secure and scalable inter-site connectivity.

The design includes hierarchical campus architecture, dynamic routing protocols, inter-domain BGP connectivity, and secure VPN-based communication across an untrusted network.

---

## Network Architecture

The simulated environment consists of four primary components:

- **Site A – Enterprise Campus Network**
- **Site B – Enterprise Campus Network**
- **Service Provider Network (ISP)**
- **Remote Client Environment**

Both enterprise sites connect to the ISP through perimeter firewalls that enforce security policies and provide VPN services.

---

## Site A Architecture

Site A is designed using a **three-tier hierarchical network architecture**, consisting of:

- Core Layer 
- Distribution Layer
- Access Layer

Internal routing within Site A is implemented using **Open Shortest Path First (OSPF)**, allowing scalable and efficient route distribution across the campus network.

At the network edge, a firewall connects to an **ISP-facing router**.  
External connectivity is established using **Border Gateway Protocol (BGP)** between the firewall and the ISP router to simulate communication with an upstream provider.

---

## Site B Architecture

Site B also follows a **three-tier hierarchical design**, but introduces a **dual-routing protocol environment** to simulate a heterogeneous enterprise network.

Two routing protocols operate within Site B:

- **OSPF**
- **EIGRP**

Route redistribution is configured on the **(BB-Core)** router to enable route exchange between the two routing domains and maintain full network reachability.

This design reflects real-world scenarios where enterprises may operate mixed routing environments during migrations or multi-vendor deployments.

---

## ISP Network

The ISP router functions as a **transit autonomous system** providing connectivity between external networks.

Separate **eBGP peerings** are established between the ISP router and:

- The firewall at **Site A**
- The firewall at **Site B**
- The **remote client router**

This configuration simulates how service providers facilitate communication between multiple customer networks.

---

## Secure Inter-Site Connectivity

Secure communication between Site A and Site B is implemented using an **IPsec site-to-site VPN tunnel**.

The VPN encrypts traffic exchanged between the two enterprise networks as it traverses the simulated public ISP infrastructure, ensuring confidentiality and integrity of corporate communications.

---

## Remote Access Connectivity

Remote users connect to enterprise resources through **SSL VPN (web-based remote access)**.

This allows the remote client environment to securely authenticate and access internal corporate services from outside the enterprise perimeter.

---

## Security Controls

Firewall policies are implemented at both sites to enforce **perimeter security and controlled traffic flow**.

These policies regulate inbound and outbound traffic based on defined access rules and network segmentation requirements.

Security controls demonstrated in this lab include:

- Controlled inbound access to internal services
- VPN traffic allowance between sites
- Segmented network zones
- Restricted inter-site traffic policies

---

## Technologies Demonstrated

### Routing Protocols
- OSPF (Internal routing)
- EIGRP (Internal routing at Site B)
- BGP (External routing with ISP)

### Network Design
- Three-tier hierarchical enterprise architecture
- Multi-site enterprise connectivity

### Security
- IPsec Site-to-Site VPN
- SSL VPN remote access
- Firewall access control policies

### DHCP
 -Core Router at site A - acts as DHCP server

 
 -Windows AD - DHCP server for site B

### Simulation Platform
- GNS3

---

## Learning Outcomes

This project demonstrates how enterprise networks combine multiple routing protocols, perimeter security mechanisms, and VPN technologies to support secure multi-site communication.

It also highlights operational considerations when integrating heterogeneous routing environments, including the use of route redistribution to maintain routing consistency across different protocol domains.
