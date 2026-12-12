<div align="center">

# 🌐 Multi-Site Network Design: Cisco Packet Tracer

**A multi-router enterprise network connecting three branch sites and a public network, using RIPv2 dynamic routing, serial WAN links, static NAT, and a DNS server.**

![Tool](https://img.shields.io/badge/Cisco-Packet%20Tracer%208.1-1BA0D7?logo=cisco&logoColor=white)
![Routing](https://img.shields.io/badge/Routing-RIPv2-blue)
![NAT](https://img.shields.io/badge/NAT-Static-orange)
![Devices](https://img.shields.io/badge/Devices-16-lightgrey)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

</div>

---

## 📖 Overview

This project is a **Cisco Packet Tracer** simulation of a small wide-area network. Three branch routers (**GAZA**, **KHANYINS**, and **RAFAH**) are connected through serial WAN links and exchange routes using **RIP version 2**. The **GAZA** router also acts as the edge of the network: it connects to a separate **public network** (router **PUBLIC_R**) that hosts a **DNS server** and a web server named `www.facebook.com`.

**Static NAT** maps every private host to a public address in the `210.11.11.0/27` range, so internal clients can reach the public servers by name.

## ✨ Features

- 🛣️ **Dynamic routing** with RIP version 2 on all four routers
- 🔗 **Serial WAN links** between the branch routers and the GAZA core router
- 🔁 **Static NAT** (inside local → inside global) for all PCs and public servers
- 🧭 **DNS server** resolving `www.facebook.com` to its public (NAT) address
- 🏢 **Three branch LANs**, each with a switch and two PCs
- 🔐 **Basic device hardening**: enable secret, console / VTY passwords, password encryption, and login banners (MOTD)
- 📜 **Telnet access list** (ACL 100) defined on the GAZA router

## 🗺️ Network Topology

![Network Topology](topology.png)

> 📸 Tip: add a screenshot of the actual Packet Tracer workspace as `docs/packet-tracer.png` and reference it here.

### Equipment

| Type | Model | Quantity | Names |
|------|-------|:--------:|-------|
| Router | Cisco 2911 | 4 | GAZA, KHANYINS, RAFAH, PUBLIC_R |
| Switch | Cisco 2960-24TT | 4 | Switch0 – Switch3 |
| PC | PC-PT | 6 | PC0 – PC5 |
| Server | Server-PT | 2 | DNS, www.facebook.com |

## 🧮 IP Addressing

### Router interfaces

| Router | Interface | IP address | Subnet mask | Connected to |
|--------|-----------|-----------|-------------|--------------|
| **GAZA** (Router0) | Gi0/0 | 192.168.70.1 | 255.255.255.0 | Switch0 (GAZA LAN), NAT inside |
| | Gi0/1 | 210.11.11.1 | 255.255.255.224 | PUBLIC_R, NAT outside |
| | Se0/0/1 | 192.168.20.2 | 255.255.255.0 | KHANYINS |
| | Se0/0/0 | 192.168.40.2 | 255.255.255.0 | RAFAH |
| **KHANYINS** (Router1) | Gi0/0 | 192.168.50.1 | 255.255.255.0 | Switch1 (LAN) |
| | Se0/0/1 | 192.168.20.1 | 255.255.255.0 | GAZA |
| **RAFAH** (Router2) | Gi0/0 | 192.168.10.1 | 255.255.255.0 | Switch2 (LAN) |
| | Se0/0/0 | 192.168.40.1 | 255.255.255.0 | GAZA |
| **PUBLIC_R** (Router3) | Gi0/0 | 192.168.60.1 | 255.255.255.0 | Switch3 (public LAN), NAT inside |
| | Gi0/1 | 210.11.11.2 | 255.255.255.224 | GAZA, NAT outside |

### End devices

| Device | IP address | Default gateway | DNS server | Site |
|--------|-----------|-----------------|------------|------|
| PC0 | 192.168.50.2 | 192.168.50.1 | 192.168.60.2 | KHANYINS |
| PC1 | 192.168.50.3 | 192.168.50.1 | 192.168.60.2 | KHANYINS |
| PC2 | 192.168.70.2 | 192.168.70.1 | 192.168.60.2 | GAZA |
| PC3 | 192.168.70.3 | 192.168.70.1 | 192.168.60.2 | GAZA |
| PC4 | 192.168.10.2 | 192.168.10.1 | 192.168.60.2 | RAFAH |
| PC5 | 192.168.10.3 | 192.168.10.1 | 192.168.60.2 | RAFAH |
| DNS | 192.168.60.2 | 192.168.60.1 | 192.168.60.2 | Public |
| www.facebook.com | 192.168.60.3 | 192.168.60.1 | 192.168.60.2 | Public |

### Static NAT table

| Inside local (private) | Inside global (public) | Device | Configured on |
|------------------------|------------------------|--------|---------------|
| 192.168.60.2 | 210.11.11.3 | DNS server | PUBLIC_R |
| 192.168.60.3 | 210.11.11.4 | www.facebook.com | PUBLIC_R |
| 192.168.10.2 | 210.11.11.5 | PC4 | GAZA |
| 192.168.10.3 | 210.11.11.6 | PC5 | GAZA |
| 192.168.70.2 | 210.11.11.7 | PC2 | GAZA |
| 192.168.70.3 | 210.11.11.8 | PC3 | GAZA |
| 192.168.50.2 | 210.11.11.9 | PC0 | GAZA |
| 192.168.50.3 | 210.11.11.10 | PC1 | GAZA |

## 🔄 Name Resolution & NAT Flow

The DNS server holds an `A` record that points `www.facebook.com` to the **public NAT address** `210.11.11.4`. The expected flow when a client opens the site is:

![DNS and NAT flow](flow.png)

1. The client sends a DNS query to `192.168.60.2` through its local router, across the serial link, and through GAZA to the public network.
2. The DNS server answers with `210.11.11.4`.
3. The client sends the HTTP request to `210.11.11.4`.
4. `PUBLIC_R` translates that address to the real server address `192.168.60.3`.

## 🛠️ Tech Stack & Concepts

| Area | Details |
|------|---------|
| Simulator | Cisco Packet Tracer 8.1 |
| Routing protocol | RIP version 2 |
| Address translation | Static NAT (inside / outside interfaces) |
| WAN | Serial links with `clock rate 2000000` |
| LAN | Ethernet via Catalyst 2960 switches (default VLAN 1) |
| Services | DNS |
| Security | Enable secret, line passwords, password encryption, MOTD banners, extended ACL |

## 📂 Repository Structure

```
final-networks-project-/
├── final project (2).pkt             # Packet Tracer project file
├── donia alleddawi_2320221958.pdf    # Project report
├── topology.png                      # Network topology diagram
├── flow.png                          # DNS + NAT traffic flow
├── LICENSE
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) **8.1 or newer** (free with a Cisco Networking Academy account)

### Run the project

```bash
# 1. Clone the repository
git clone https://github.com/DuniaAlleddawi/final-networks-project-.git

# 2. Open final_project.pkt with Cisco Packet Tracer
```

Then switch to **Simulation mode** to watch packets travel across the network.

## ✅ Testing & Verification

Try the following from a PC command prompt:

```text
ping 192.168.60.2            # reach the DNS server across the WAN
nslookup www.facebook.com    # resolve the name using the DNS server
ping 210.11.11.4             # reach the web server through its NAT address
```

Or open the **Web Browser** on any PC and visit `www.facebook.com`.

Useful commands on the routers:

```text
show ip route                # verify RIP-learned routes
show ip nat translations     # verify NAT entries
show ip interface brief      # verify interface status
show running-config          # view the full configuration
```

## 🗺️ Roadmap / Possible Improvements

- [ ] Apply the telnet ACL to a VTY line or interface (it is currently defined but not applied)
- [ ] Replace Telnet with **SSH** and add a login username
- [ ] Add `ip nat inside` on the GAZA serial interfaces if remote LAN traffic must be translated
- [ ] Add **DHCP** instead of static IP addresses on PCs
- [ ] Replace static NAT with **NAT overload (PAT)** for internal clients
- [ ] Migrate from RIPv2 to **OSPF** for faster convergence
- [ ] Segment LANs with **VLANs** and add port security on the switches
- [ ] Apply the same hardening (passwords, banner) on PUBLIC_R

## 🤝 Contributing

Contributions and suggestions are welcome:

1. Fork the project
2. Create your feature branch: `git checkout -b feature/amazing-feature`
3. Commit your changes: `git commit -m "Add amazing feature"`
4. Push to the branch: `git push origin feature/amazing-feature`
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See [`LICENSE`](LICENSE) for more information.

## 👩‍💻 Author

**Dunia Alleddawi**

- GitHub: [@DuniaAlleddawi](https://github.com/DuniaAlleddawi)

---

<div align="center">

⭐ If you found this project useful, consider giving it a star!

</div>
