<p align="right"><a href="README.es.md">Español</a></p>

<h1 align="center">Phase 3 hub-and-spoke DMVPN with IKEv2 and EIGRP</h1>

[Video](https://youtu.be/p5YHZzax3G0) · [Technical report (PDF)](docs/technical-report.en.pdf)

> The screenshots come from the original lab. Identifying details have been masked in this edition. The configuration files use placeholders for private fields. Use them as references.

R1-HUB advertises routes to the two branches. In DMVPN Phase 3, an NHRP redirect lets a spoke learn a shorter path. The route, NHRP cache and traceroute below show how to distinguish the initial path from a direct connection.

## Contents

1. [Project overview](#project-overview)
2. [Lab objective](#lab-objective)
3. [Topology](#topology)
4. [Repository structure](#repository-structure)
5. [IP addressing](#ip-addressing)
6. [VPN Parameters](#vpn-parameters)
7. [Explanation of DMVPN Phase 3](#explanation-of-dmvpn-phase-3)
8. [Configurations](#configurations)
9. [Verification](#verification)
10. [Connectivity tests](#connectivity-tests)
11. [Validation summary](#validation-summary)
12. [Result](#result)

## Project overview

This project documents a **Phase 3 hub-and-spoke DMVPN** using **IKEv2**, **IPsec**, **multipoint GRE**, **NHRP** and **EIGRP** for dynamic routing.

The lab connects three sites. **R1-HUB** is the central router, and **R2-SPOKE1** and **R3-SPOKE2** serve the branches. The **ISP** router represents the public network and provides WAN reachability only. Traffic between the private LANs travels through the protected DMVPN tunnel.

## Lab objective

Build a **point-to-multipoint VPN** in which branches can communicate securely and dynamically without a manually configured point-to-point tunnel for every router pair.

The lab exercises five aspects of the design.

- Dynamic spoke registration with the hub through NHRP.
- Tunnel protection with IKEv2 and IPsec.
- Automatic network advertisement through EIGRP.
- Communication between remote sites through a DMVPN cloud.
- Phase 3 operation through NHRP redirects and shortcuts.

## Topology

![DMVPN Phase 3 Topology](images/01_topologia.png)

The diagram shows the full GNS3 topology. It includes a **hub-and-spoke** design with R1-HUB, R2-SPOKE1, R3-SPOKE2 and an ISP router, as well as the access switches and test PCs at each site.

R1-HUB is the NHRP server. R2 and R3 register with the hub and can establish shortcuts to communicate directly when needed.

The topology consists of the following devices:

| Device | Function |
|---|---|
| R1-HUB | Central router, NHRP server and DMVPN cloud control point. |
| R2-SPOKE1 | Remote branch 1. Registers with the HUB and participates in the DMVPN cloud. |
| R3-SPOKE2 | Remote branch 2. Registers with the HUB and participates in the DMVPN cloud. |
| ISP | Simulated public network in GNS3. Only carries WAN traffic. |
| SW-HUB | Access switch for the HUB LAN. |
| SW-SPOKE-1 | Access switch for the SPOKE1 LAN. |
| SW-SPOKE-2 | Access switch for the SPOKE2 LAN. |
| PC-HUB | Test host located in the HUB LAN. |
| PC-SPOKE-1 | Test host located in the SPOKE1 LAN. |
| PC-SPOKE-2 | Test host located in the SPOKE2 LAN. |

The idea of the topology is to simulate a company with a main office and two branches. The ISP functions as the transport medium, while DMVPN allows building a virtual private network over that public network.

## Repository structure

| Folder | Lab material |
| --- | --- |
| [`configs/`](configs/) | Configurations for R1, R2, R3, the ISP, the switches and the VPCS hosts. |
| [`images/`](images/) | Topology and lab evidence. The guide includes 8 images alongside the steps they illustrate. |
| `docs/` | Technical report linked at the top of the guide and a Spanish translation of the license. |

### Configuration file

- **Workstations at all three sites** · [`VPCS.txt`](configs/VPCS.txt)

## IP addressing

### Simulated public WAN network

| Link | Device | Interface | IP address | Neighbor |
|---|---|---|---|---|
| ISP - R1 | ISP | G0/0 | 20.25.8.1/30 | R1-HUB: 20.25.8.2 |
| R1 - ISP | R1-HUB | G0/0 | 20.25.8.2/30 | ISP: 20.25.8.1 |
| ISP - R2 | ISP | G0/1 | 20.25.8.5/30 | R2-SPOKE1: 20.25.8.6 |
| R2 - ISP | R2-SPOKE1 | G0/0 | 20.25.8.6/30 | ISP: 20.25.8.5 |
| ISP - R3 | ISP | G0/2 | 20.25.8.9/30 | R3-SPOKE2: 20.25.8.10 |
| R3 - ISP | R3-SPOKE2 | G0/0 | 20.25.8.10/30 | ISP: 20.25.8.9 |

### DMVPN tunnel network

| Router | Interface | IP address |
|---|---|---|
| R1-HUB | Tunnel0 | 172.16.45.1/24 |
| R2-SPOKE1 | Tunnel0 | 172.16.45.2/24 |
| R3-SPOKE2 | Tunnel0 | 172.16.45.3/24 |

### Internal LAN Networks

| Site | Network | Gateway | Test Host |
|---|---|---|---|
| HUB | 192.168.45.0/24 | 192.168.45.1 | PC-HUB: 192.168.45.10 |
| SPOKE1 | 192.168.84.0/24 | 192.168.84.1 | PC-SPOKE-1: 192.168.84.10 |
| SPOKE2 | 192.168.8.0/24 | 192.168.8.1 | PC-SPOKE-2: 192.168.8.10 |

## VPN Parameters

| Parameter | Value |
|---|---|
| Type of VPN | DMVPN Hub and Spoke multipoint |
| Phase | Phase 3 |
| Tunnel Protocol | GRE multipoint |
| Control protocol | NHRP |
| Security | IPsec |
| Negotiation | IKEv2 |
| IKEv2 Encryption | AES-CBC-256 |
| IKEv2 Integrity | SHA-256 |
| Diffie-Hellman Group | Group 14 |
| Authentication | Pre-Shared Key |
| PSK | `<LAB_KEY>` |
| IPsec transform-set | ESP-AES 256 + ESP-SHA256-HMAC |
| IPsec Mode | Transport |
| NHRP Network ID | 45 |
| NHRP Authentication | <NHRP_KEY> |
| Tunnel Key | 45 |
| MTU | 1400 |
| TCP MSS | 1360 |
| Dynamic routing | EIGRP AS 45 |

## Explanation of DMVPN Phase 3

DMVPN allows creating a multipoint VPN cloud. Instead of creating separate tunnels between each router, a single multipoint tunnel interface is created. The HUB acts as a central registration point, and the spokes register against it using NHRP.

In **Phase 3**, the HUB can function as an initial path for traffic between spokes. When a spoke attempts to reach another spoke, the traffic can first pass through the HUB. If the HUB detects that the source and destination belong to the same DMVPN cloud, it sends an NHRP redirection to indicate to the source spoke that it can create a direct path to the destination spoke.

The key difference is this:

- **Phase 1:** traffic between spokes passes through the HUB.
- **Phase 2:** the spoke learns routes with the real next-hop of the other spoke.
- **Phase 3: The traffic can originate from the HUB, but the HUB redirects to the spoke to create a direct shortcut.

In this environment, R1-HUB handles registration and redirection, while R2-SPOKE1 and R3-SPOKE2 have the ability to create shortcuts. IKEv2 negotiates security, IPsec encrypts the traffic, and EIGRP dynamically announces LANs.

## Configurations

The reference configurations are in the shared folder [`configs`](configs/):

| Device | File |
|---|---|
| R1-HUB | [`configs/R1-HUB.cfg`](configs/R1-HUB.cfg) |
| R2-SPOKE1 | [`configs/R2-SPOKE1.cfg`](configs/R2-SPOKE1.cfg) |
| R3-SPOKE2 | [`configs/R3-SPOKE2.cfg`](configs/R3-SPOKE2.cfg) |
| ISP | [`configs/ISP.cfg`](configs/ISP.cfg) |
| Switches | [`configs/SWITCHES.cfg`](configs/SWITCHES.cfg) |

## Verification

To verify the functionality of the VPN, these commands were used:

```cisco
show ip interface brief
show crypto ikev2 sa
show crypto ipsec sa
show dmvpn
show ip nhrp
show ip eigrp neighbors
show ip route eigrp
traceroute 192.168.8.1 source 192.168.84.1
```

The verification confirms that:

1. The physical interfaces and Tunnel0 are active.
2. IKEv2 negotiates correctly and shows status `READY`.
3. DMVPN registers the spokes against the HUB.
4. NHRP resolves tunnel addresses and NBMA addresses.
5. EIGRP learns routes dynamically between the sites.
6. The traceroute from SPOKE1 to SPOKE2 demonstrates communication between remote LANs.

## Connectivity tests

### Active interfaces on R1-HUB

![R1 show ip interface brief](images/02_r1_show_ip_interface_brief.png)

The screenshot shows the output of `show ip interface brief` executed in R1-HUB. It shows the WAN interface, the LAN interface, and the virtual Tunnel0 interface.

| Interface | IP | Status | Function |
|---|---|---|---|
| GigabitEthernet0/0 | 20.25.8.2 | up/up | WAN link towards the ISP. |
| GigabitEthernet0/1 | 192.168.45.1 | up/up | Gateway of the HUB's LAN. |
| Tunnel0 | 172.16.45.1 | up/up | DMVPN cloud interface. |

**What it demonstrates:**
Confirms that the HUB has its main interfaces operational. The status `up/up` indicates that the physical layer and line protocol are functioning correctly.

**Why it matters:**
The address 20.25.8.2 is the NBMA address of the HUB used by the spokes to find it over the public network. The address 172.16.45.1 identifies the HUB within the DMVPN tunnel.

### Active interfaces on R3-SPOKE2

![R3 show ip interface brief](images/03_r3_show_ip_interface_brief.png)

The screenshot shows the interface status in R3-SPOKE2. It validates that R3 has WAN connectivity, LAN connectivity, and Tunnel0 active.

| Interface | IP | Status | Function |
|---|---|---|---|
| GigabitEthernet0/0 | 20.25.8.10 | up/up | WAN link towards the ISP. |
| GigabitEthernet0/1 | 192.168.8.1 | up/up | LAN Gateway of SPOKE2. |
| Tunnel0 | 172.16.45.3 | up/up | DMVPN Interface of SPOKE2. |

**What it demonstrates:**
Confirms that R3 is properly integrated into the topology. Its WAN allows access to the HUB via the ISP, its LAN connects the SPOKE2 network, and Tunnel0 confirms its participation in the DMVPN cloud.

### IKEv2 active in R3-SPOKE2

![R3 show crypto ikev2 sa](images/04_r3_show_crypto_ikev2_sa.png)

The screenshot shows the command `show crypto ikev2 sa` in R3-SPOKE2. The IKEv2 session status appears as `READY`, indicating that the security negotiation between R3 and R1-HUB was successful.

| Field | Observed Value |
|---|---|
| Local | 20.25.8.10/500 |
| Remote | 20.25.8.2/500 |
| Status | READY |
| Encryption | AES-CBC 256 |
| PRF | SHA256 |
| Hash | SHA256 |
| DH Group | 14 |
| Authentication | PSK |

**What it demonstrates:**
Validates that IKEv2 is functioning correctly. R3 successfully authenticated with the HUB using a pre-shared key, and both routers negotiated the cryptographic parameters.

**Why it matters:**
IKEv2 is the security negotiation. If this session is not in state `READY`, IPsec cannot properly protect the tunnel traffic.

### DMVPN in R1-HUB with two registered peers

![R1 show dmvpn](images/05_r1_show_dmvpn.png)

This capture shows the command `show dmvpn` executed in R1-HUB. The router appears as a Hub type and shows two registered NHRP peers.

| Peer NBMA | Peer Tunnel | Status | Attribute |
|---|---|---|---|
| 20.25.8.6 | 172.16.45.2 | UP | D |
| 20.25.8.10 | 172.16.45.3 | UP | D |

**What it demonstrates:**
Confirms that R2 and R3 registered correctly against R1-HUB. The attribute `D` means that the entries are dynamic, which is correct for the HUB because the spokes register via NHRP.

**Why it matters:**
The output shows that the HUB fulfills its central function: receiving and maintaining NHRP registrations from the spokes. Without this registration, there would be no functional DMVPN cloud.

### NHRP in R2-SPOKE1 towards the HUB

![R2 show ip nhrp](images/06_r2_show_ip_nhrp.png)

The screenshot shows the output of `show ip nhrp` executed in R2-SPOKE1. R2 has an NHRP entry towards the HUB.

| Field | Observed Value |
|---|---|
| HUB Tunnel IP | 172.16.45.1 |
| HUB NBMA | 20.25.8.2 |
| Type | static |
| Interface | Tunnel0 |

**What it demonstrates:**
Confirms that R2 knows the relationship between the HUB's tunnel IP and its WAN IP. This information is necessary for the spoke to initially find the HUB and register in the DMVPN cloud.

**Relationship with Phase 3:**
In Phase 3, R2 first relies on the HUB for registration and discovery. It can then accept redirects from the HUB to create shortcuts to other spokes.

### Traceroute from SPOKE1 to SPOKE2

![R2 traceroute](images/07_r2_traceroute_spoke_to_spoke.png)

The screenshot shows a `traceroute` executed from R2-SPOKE1 to the LAN of R3-SPOKE2, using the LAN of R2 as the source.

| Source | Destination | Purpose |
|---|---|---|
| 192.168.84.1 | 192.168.8.1 | Validate communication between SPOKE1 and SPOKE2. |

| Hop | IP | Interpretation |
|---|---|---|
| 1 | 172.16.45.1 | R1-HUB within the DMVPN tunnel. |
| 2 | 172.16.45.3 | R3-SPOKE2 within the DMVPN tunnel. |

**What it demonstrates:**
Confirms that R2 can reach the network of R3 using the DMVPN cloud. It also demonstrates that dynamic routing allows reaching remote LANs that are not directly connected.

**Relationship with Phase 3:**
In Phase 3, it is normal for traffic to initially pass through the HUB. Later, through NHRP redirect and shortcut, the spokes can optimize the path when the corresponding dynamic entry is created.

### DMVPN in R2-SPOKE1

![R2 show dmvpn](images/08_r2_show_dmvpn.png)

This image shows the `show dmvpn` command in R2-SPOKE1. R2 appears as a Spoke type and shows the HUB as its primary peer.

| Peer NBMA | Peer Tunnel | Status | Attribute |
|---|---|---|---|
| 20.25.8.2 | 172.16.45.1 | UP | S |

**What it demonstrates:**
Confirms that R2-SPOKE1 is correctly connected to the HUB within the DMVPN cloud. The attribute `S` indicates that the entry is static, because the spoke needs to manually know the HUB to initiate NHRP registration.

**Why it matters:**
The output confirms the basis of the Hub and Spoke design: the spokes first know the HUB, register with it, and from there can discover paths to other routers within the cloud.

## Validation summary

| Evidence | What it verifies |
|---|---|
| Topology | Hub-and-spoke design with an ISP, switches and PCs. |
| R1 show ip interface brief | Active WAN, LAN and Tunnel0 interfaces at the hub. |
| R3 show ip interface brief | Active WAN, LAN and Tunnel0 interfaces at SPOKE2. |
| R3 show crypto ikev2 sa | Successful IKEv2 negotiation in the READY state. |
| R1 show dmvpn | R2 and R3 dynamically registered at the hub. |
| R2 show ip nhrp | NHRP mapping from SPOKE1 to the hub. |
| R2 traceroute | Communication between the SPOKE1 and SPOKE2 LANs. |
| R2 show dmvpn | SPOKE1 connected to the hub in the DMVPN cloud. |

## Result

The hub displayed both spokes. R3 showed an IKEv2 session in `READY` state and R2 could reach the other branch. The path is visible in the traceroute and the peer list on R2.

### Check whether the path changed

On R2, trace the route to the R3 LAN and save the peer table. Repeat both checks after traffic flows between the sites. Look for the destination peer and compare the hops in the two traces. A registration on the hub shows that a branch announced itself. The trace from the branch shows which path it used.

---

iClexi · [MIT License](LICENSE)
