# Nigel Law Firm Network: Requirements & Design

![Nigel law firm network topology](Topology.png)

Group 3 coursework for **Data Communication & Networking** at Victoria University Kampala. The project documents a proposed network for a small law firm with three floors, a server room, 22 users and 30 end devices.

> **Status and scope:** A student design and Cisco Packet Tracer project, not a deployed law-firm network or a security assessment. The design details below are documented design intent; this README does not claim that every listed service or control was configured and tested in the `.pkt` file.

## Project goals

- Connect staff areas on three floors using a maintainable extended-star layout.
- Separate departments and servers into VLANs with a documented IPv4 plan.
- Plan shared services for file access, DHCP/DNS, printing and VoIP.
- Consider confidential case-file access, reception/guest separation and basic network controls.
- Practise documenting and modelling a small organisation's network in Packet Tracer.

## Topology and devices

The design describes a Cisco 2811 router, one Cisco 2960 core switch and four access switches (ground floor, first floor, second floor and server farm). Cat6 is specified for LAN links; a fibre ISP link and WPA2-PSK wireless access are part of the written design. A central file server, DHCP/DNS server, three network printers and Call Manager Express VoIP are also listed as planned services. Treat these as design specifications, not proof of live or production operation.

## Addressing and segmentation

The documented address block is `192.168.10.0/24`, divided into `/28` networks (mask `255.255.255.240`), one for each listed VLAN.

| VLAN | Department / use | Subnet | Gateway | Usable hosts |
|---:|---|---|---|---|
| 10 | Front Desk | `192.168.10.0/28` | `192.168.10.1` | `.2–.14` |
| 20 | Partners Chambers | `192.168.10.16/28` | `192.168.10.17` | `.18–.30` |
| 30 | Associates / Legal | `192.168.10.32/28` | `192.168.10.33` | `.34–.46` |
| 40 | Accounts & Finance | `192.168.10.48/28` | `192.168.10.49` | `.50–.62` |
| 50 | Managing Partner | `192.168.10.64/28` | `192.168.10.65` | `.66–.78` |
| 60 | IT / Admin / Library + Servers | `192.168.10.80/28` | `192.168.10.81` | `.82–.94` |

The design assigns the file server `192.168.10.86` and DHCP/DNS server `192.168.10.87`. The written policy calls for reception/guest isolation, an ACL preventing Front Desk access to the file server, a router firewall, DHCP snooping and encryption on the file server. These controls should be verified in the actual project before described as enforced.

## How to open and inspect

1. Install [Cisco Packet Tracer](https://www.netacad.com/cisco-packet-tracer).
2. Clone or download this repository and open [`coursework.pkt`](https://github.com/S-elijah/Nigel-law-firm-network-design/blob/main/coursework.pkt).
3. Use the report and presentation as design references: [`Nigel-Law-Firm-Network-Report-PUBLIC.docx`](https://github.com/S-elijah/Nigel-law-firm-network-design/blob/main/Nigel-Law-Firm-Network-Report-PUBLIC.docx) and [`Nigel-Law-Firm-Network-Design.pptx`](https://github.com/S-elijah/Nigel-law-firm-network-design/blob/main/Nigel-Law-Firm-Network-Design.pptx).
4. Inspect the saved topology and device configurations, then run and record tests in your installed Packet Tracer version. Do not treat the design table alone as a test result.

## Tests and evidence

The repository contains two root-level topology-named images ([`Topology.png`](https://github.com/S-elijah/Nigel-law-firm-network-design/blob/main/Topology.png) and [`topology.png`](https://github.com/S-elijah/Nigel-law-firm-network-design/blob/main/topology.png)). No named CLI or test-result screenshots are listed. This README therefore makes no claim that DHCP, DNS, routing, VoIP, ACLs, Wi-Fi isolation or firewall behaviour has passed a test. For a useful verification record, add dated screenshots or command output for VLANs/trunks, addressing, DHCP/DNS, permitted and denied server access, wireless separation and any VoIP service that is actually configured.

## Security and publishing precautions

- Use only synthetic lab data; never put real client names, case files or firm credentials in the Packet Tracer file, report or screenshots.
- Review device configurations and all files before publishing. Replace lab passwords locally; redact credentials, keys and sensitive output from screenshots.
- Do not claim that an ACL, firewall, encryption or guest isolation is active until the configuration and both allowed and denied paths have been checked.
- Test only in an isolated lab and on systems you own or are authorised to use.

## Limitations and potential value

This is a classroom-scale model. It does not establish production security, capacity, resilience, legal compliance or suitability for a real law firm. Device support and simulated behaviour can differ by Packet Tracer version; redundancy and recovery are not documented as tested. As a learning artefact, it can help students reason about segmentation, address planning and service placement before building a lab. Any real deployment would require requirements gathering, risk review, secure configuration, operational planning and independent testing.

## Possible improvements

- Reconcile the Packet Tracer file, report and diagrams; document which designed services and controls are actually configured.
- Add a labelled, current topology image and reproducible test evidence, including negative access tests for the file server.
- Review subnet capacity against the stated user/device count and record reserved addresses, DHCP scopes and exclusions.
- Document backup, recovery, monitoring, switch management and safe credential handling; do not present untested controls as complete.

## Authors and project files

Group 3, Victoria University Kampala. Report author and repository owner: [Elijah Senabulya](https://github.com/S-elijah).
