<div align="center">

# 🌐 DMP Multi-Site Enterprise Network

**CSE421 Computer Networks project, built in Cisco Packet Tracer**

![Cisco Packet Tracer](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-RIPv2%20%2B%20Static-2E7D32)
![Addressing](https://img.shields.io/badge/Addressing-VLSM-F57C00)
![Services](https://img.shields.io/badge/Services-DHCP%20%7C%20DNS%20%7C%20Web%20%7C%20Email-6A1B9A)

</div>

This project connects seven sites of a DMP network into one working internetwork. A single `83.46.0.0/16` block is divided with VLSM, the sites are joined by RIPv2 and static routing, and shared servers provide DHCP, DNS, web and email.

## 📸 Network Topology

![Network topology in Cisco Packet Tracer](assets/network-topology.jpeg)

The network has two halves that meet at a central switch (`83.46.4.48/29`):

- **RIPv2 side:** DHQ, MOT and CCC, joined in a triangle of serial links.
- **Static side:** DTC, GUL, UTT and CCU. UTT connects through GUL, and CCU connects through DTC.

| Device | Model | Count |
|---|---|:---:|
| Routers | Cisco 2901 | 7 |
| Switches | Cisco 2960-24TT | 8 |
| PCs | PC-PT | 14 |
| Printers | Printer-PT | 7 |
| Servers | Server-PT | 6 |

## ✨ Features

- **VLSM** subnets sized to each site's host requirement
- **RIPv2** with auto-summary disabled on DHQ, MOT and CCC
- **Static routing** on DTC, GUL and UTT, and a default route on CCU
- **Route redistribution** on CCC, which passes static routes into RIP
- **Floating static route** on GUL as a backup path to the DTC LAN
- **Centralised DHCP** that reaches remote sites through `ip helper-address`
- **DNS, web and email servers** shared across the network

## 🧮 VLSM Subnetting

### Site LANs and central switch

| Network | Hosts needed | Subnet | Mask | Usable hosts |
|---|:---:|---|---|:---:|
| DHQ | 450 | `83.46.0.0/23` | 255.255.254.0 | 510 |
| MOT | 240 | `83.46.2.0/24` | 255.255.255.0 | 254 |
| CCC | 110 | `83.46.3.0/25` | 255.255.255.128 | 126 |
| DTC | 58 | `83.46.3.128/26` | 255.255.255.192 | 62 |
| GUL | 50 | `83.46.3.192/26` | 255.255.255.192 | 62 |
| UTT | 26 | `83.46.4.0/27` | 255.255.255.224 | 30 |
| CCU | 12 | `83.46.4.32/28` | 255.255.255.240 | 14 |
| Central switch (CCC, DTC, GUL) | 3 | `83.46.4.48/29` | 255.255.255.248 | 6 |

### Serial links

| Link | Subnet | Endpoints |
|---|---|---|
| DHQ – CCC | `83.46.4.56/30` | DHQ `.57`, CCC `.58` |
| CCC – MOT | `83.46.4.60/30` | CCC `.61`, MOT `.62` |
| MOT – DHQ | `83.46.4.64/30` | MOT `.65`, DHQ `.66` |
| DTC – GUL | `83.46.4.68/30` | DTC `.69`, GUL `.70` |
| DTC – CCU | `83.46.4.72/30` | DTC `.73`, CCU `.74` |
| GUL – UTT | `83.46.4.76/30` | GUL `.77`, UTT `.78` |

<details>
<summary><b>Show the VLSM tree</b></summary>
<br>

<img src="assets/vlsm-tree.jpg" alt="Handwritten VLSM tree dividing 83.46.0.0/16" width="550">

</details>

## 📋 Addressing Table

All PCs get their addresses from DHCP. Routers, servers and printers use static addresses.

### Routers

| Router | G0/0 | G0/1 | S0/3/0 | S0/3/1 |
|---|---|---|---|---|
| **DHQ** | 83.46.0.1/23 | – | 83.46.4.66/30 | 83.46.4.57/30 |
| **MOT** | 83.46.2.1/24 | – | 83.46.4.65/30 | 83.46.4.62/30 |
| **CCC** | 83.46.3.1/25 | 83.46.4.49/29 | 83.46.4.58/30 | 83.46.4.61/30 |
| **DTC** | 83.46.4.50/29 | 83.46.3.129/26 | 83.46.4.73/30 | 83.46.4.69/30 |
| **GUL** | 83.46.4.51/29 | 83.46.3.193/26 | 83.46.4.77/30 | 83.46.4.70/30 |
| **UTT** | 83.46.4.1/27 | – | 83.46.4.78/30 | – |
| **CCU** | 83.46.4.33/28 | – | 83.46.4.74/30 | – |

### Servers

| Server | Site | IP address | Gateway |
|---|---|---|---|
| `mail.dmp.gov.bd` | DHQ | 83.46.0.2 | 83.46.0.1 |
| DHQ DHCP | DHQ | 83.46.0.3 | 83.46.0.1 |
| `mail.motijheel.gov.bd` | MOT | 83.46.2.2 | 83.46.2.1 |
| DNS | DTC | 83.46.3.130 | 83.46.3.129 |
| `www.portal.dmp.gov.bd` | DTC | 83.46.3.131 | 83.46.3.129 |
| DTC DHCP | DTC | 83.46.3.132 | 83.46.3.129 |

<details>
<summary><b>Show PCs and printers</b></summary>
<br>

| Site | PCs (DHCP) | Printer | Printer IP | Gateway |
|---|---|---|---|---|
| DHQ | PC0, PC1 | Printer0 | 83.46.0.4 | 83.46.0.1 |
| MOT | PC2, PC3 | Printer1 | 83.46.2.3 | 83.46.2.1 |
| CCC | PC4, PC5 | Printer2 | 83.46.3.2 | 83.46.3.1 |
| DTC | PC10, PC11 | Printer5 | 83.46.3.133 | 83.46.3.129 |
| GUL | PC6, PC7 | Printer3 | 83.46.3.194 | 83.46.3.193 |
| UTT | PC8, PC9 | Printer4 | 83.46.4.2 | 83.46.4.1 |
| CCU | PC12, PC13 | Printer6 | 83.46.4.34 | 83.46.4.33 |

</details>

## ⚙️ Configuration Highlights

The complete commands for all seven routers are in the [configuration PDF](VLSM%20%2B%20Address%20Table%20%2B%20Router%20Config_Project.pdf).

### Routing

CCC runs RIPv2 and also holds static routes to the DTC, GUL, UTT and CCU networks. Redistributing them lets DHQ and MOT learn those networks automatically:

```text
router rip
 version 2
 no auto-summary
 network 83.0.0.0
 redistribute static
```

GUL reaches the DTC LAN over the serial link. If that route is lost, a second route with administrative distance 150 takes over through the central switch:

```text
ip route 83.46.3.128 255.255.255.192 83.46.4.69
ip route 83.46.3.128 255.255.255.192 83.46.4.50 150
```

### DHCP

| DHCP source | Address | Remote sites relayed to it |
|---|---|---|
| DHQ DHCP server | 83.46.0.3 | UTT |
| MOT router | 83.46.2.1 | CCC |
| DTC DHCP server | 83.46.3.132 | GUL, CCU |

Each remote router forwards its clients' requests with a helper address, for example on UTT:

```text
interface g0/0
 ip helper-address 83.46.0.3
```

## 🚀 Getting Started

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Clone or download this repository.
3. Open `Final Project_CSE421.pkt` and wait for the link lights to turn green.

### Things to try

| Test | How |
|---|---|
| DHCP | On any PC, open **Desktop → IP Configuration** and select **DHCP** |
| Connectivity | From PC0, run `ping 83.46.4.34` (Printer6 at CCU) |
| DNS and web | In a PC's **Web Browser**, open `www.portal.dmp.gov.bd` |
| Routing | On a router, run `show ip route` |
| RIP | On DHQ, MOT or CCC, run `show ip protocols` |
| Path tracing | From PC0, run `tracert 83.46.4.2` (Printer4 at UTT) |

## 📁 Repository Contents

| File | Description |
|---|---|
| [Final Project_CSE421.pkt](Final%20Project_CSE421.pkt) | Packet Tracer network file |
| [VLSM + Address Table + Router Config_Project.pdf](VLSM%20%2B%20Address%20Table%20%2B%20Router%20Config_Project.pdf) | VLSM working, addressing table and router commands |
| [WORK DISTRIBUTION_CSE421_project.pdf](WORK%20DISTRIBUTION_CSE421_project.pdf) | Team work distribution |
| [assets/](assets/) | Images used in this README |

## 👥 Team

| Member | Contribution |
|---|---|
| **Anik Fouzder** | DHCP, topology setup, addressing table |
| **Sadia Saleha Katha** | Email, DHQ, MOT and CCC router configuration |
| **Khandoker Md. Ragib Ahsan** | Static routing, VLSM, static IP addressing |
| **Aryan Reza** | Dynamic routing, DTC, GUL, UTT and CCU router configuration |
