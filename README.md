# Secure Multi-Site Network Design in Cisco Packet Tracer

A hands-on lab by Soriful Islam Shoaib: designing, configuring and testing a hardened network for a simulated bank, **OriginBank**, with firewalled zones and an encrypted VPN between sites.

## What I did

- Split the network into DMZ, HQ and branch zones, each with its own subnet.
- Configured OSPF routing, VLANs, 802.1Q trunking and inter-VLAN routing.
- Set up a Cisco ASA firewall with ACLs and NAT/PAT, so only permitted traffic passes between zones.
- Connected HQ and the branch with an AES-256 site-to-site IPsec VPN.
- Replaced Telnet with SSH v2 and AAA for managing devices.
- Added IOS IPS and a central Syslog server for monitoring.
- Compared the design with NIST SP 800-207 (Zero Trust) and listed where the gaps are.

## The problem

OriginBank's existing network had no real security design. POP3 and ICMP were exposed on public-facing interfaces, and there was no access control between zones, no encrypted management, no VPN between sites and no intrusion detection. An attacker with basic access could list devices, move between them and take data unchallenged. This project redesigns the network from the ground up.

## Architecture

![Architecture diagram: the ASA firewall separates the DMZ, the HQ LAN and the outside network, and an IPsec VPN links HQ to the branch](docs/images/architecture.svg)

**Packet Tracer topology**

<img width="1660" height="682" alt="Packet Tracer topology showing the DMZ, headquarters, branch, router core and external network" src="https://github.com/user-attachments/assets/fdcc9126-5888-4467-b012-0eaf87624745" />

## Environment

| Item | Value |
| --- | --- |
| Simulator | Cisco Packet Tracer |
| Firewall | Cisco ASA (DMZ security level 60, HQ security level 100) |
| Routing | OSPF |
| Segmentation | VLANs, 802.1Q trunking, inter-VLAN routing |
| Access control | Extended ACLs on the routers and the ASA |
| Device management | SSH v2 and AAA (local) |
| VPN | IPsec site-to-site: IKEv1, AES-256, SHA-HMAC |
| Intrusion prevention | IOS IPS (signature-based) |
| Services | DHCP, DNS, web (DMZ), Syslog/NTP |
| Address translation | NAT/PAT on the ASA |

### IP plan

| Zone | Subnet | Hosts |
| --- | --- | --- |
| DMZ | `192.168.0.0/26` | Web server `.2`, Exchange mail server `.3`, public DNS server `.4` |
| HQ LAN | `192.168.0.64/26` | Internal DNS/DHCP `.66`, Syslog/NTP `.67`, workstations from `.68` |
| Branch LAN | `192.168.0.128/25` | Branch DNS/DHCP `.130`, workstations from `.131` |

## Documentation

| Document | Contents |
| --- | --- |
| [Phase 1: Architecture and IP design](docs/01-architecture-and-ip-design.md) | IP plan, DHCP, device hardening, DNS, web and Syslog |
| [Phase 2: Routing and segmentation](docs/02-routing-and-segmentation.md) | OSPF, VLAN trunking and router-on-a-stick |
| [Phase 3: Firewall, ACLs and VPN](docs/03-firewall-acl-vpn.md) | ASA zones, ACL rules, NAT/PAT, SSH/AAA and the IPsec VPN |
| [Phase 4: IPS and security analysis](docs/04-ips-and-security-analysis.md) | IOS IPS, Zero Trust analysis and how the IPsec encryption works |
| [Packet Tracer file](enterprise-network-security-lab.pkt) | The full lab, ready to open |

## Key takeaways

- **OSPF instead of RIPv2:** it converges faster and scales better across several sites.
- **Web server in the DMZ:** if it is compromised, the ASA blocks traffic from the DMZ to HQ by default, so the attacker is contained.
- **IPsec instead of plain GRE:** GRE does not encrypt, and traffic between the sites carries sensitive banking data.
- **SSH instead of Telnet:** Telnet sends passwords in plain text, so one packet capture could expose them.

## Open the lab

1. Install [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) (version 8 or later recommended).
2. Open `enterprise-network-security-lab.pkt`.
3. Open the CLI on any device to inspect its configuration.

| Command | What it checks |
| --- | --- |
| `show ip ospf neighbor` | OSPF neighbours |
| `show interfaces trunk` | VLAN trunk ports |
| `show crypto isakmp sa` | VPN phase 1 |
| `show crypto ipsec sa` | VPN tunnel and packet counters |
| `show ip ips all` | Active IPS signatures |
| `show running-config` | Full device configuration |

> This is a simulation, not a production network. Any passwords and keys in the documentation are lab values only.
