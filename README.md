*This project has been created as part of the 42 curriculum by dbouizem.*

# NetPractice

<p align="center">
  <strong>IPv4 addressing, subnetting, routing, and gateway practice</strong>
</p>

<p align="center">
  <a href="https://github.com/dbouizem/Guide-NetPractice"><strong>Guide</strong></a>
  ·
  <a href="https://github.com/dbouizem/Guide-NetPractice/blob/main/FR/README.md"><strong>Documentation</strong></a>
  ·
  <a href="https://github.com/dbouizem/Guide-NetPractice/blob/main/FR/15.%20Fiche%20de%20r%C3%A9vision%20NetPractice.md"><strong>Revision Sheet</strong></a>
  ·
  <a href="https://github.com/dbouizem/Guide-NetPractice/blob/main/README.md#niveaux"><strong>Levels</strong></a>
</p>

---

## Description

NetPractice is a practical networking project from the 42 curriculum.

The goal is to solve **10 network configuration levels** in a browser-based interface. Each level contains a network diagram with missing or incorrect values. The objective is to configure the editable fields so that all requested hosts can communicate correctly.

## Project Scope

| Area | What is practiced |
| --- | --- |
| IPv4 addressing | Assigning valid addresses to interfaces. |
| Subnetting | Calculating network ranges with masks and CIDR. |
| Routing | Choosing destinations and next hops. |
| Gateways | Sending traffic outside a local network. |
| Routers and switches | Understanding local and remote communication. |
| Internet routes | Adding return routes when needed. |

## Instructions

Download the NetPractice archive from the project page, extract it, then run:

```sh
./run.sh
```

This starts a local web server and opens the NetPractice interface in a browser.

If `run.sh` does not work, start a local server manually:

```sh
python3 -m http.server 49242
```

Then open:

```text
http://localhost:49242
```

The port can be changed if needed.

> [!IMPORTANT]
> Enter the correct 42 login in the interface before solving the levels. The exported configuration files are generated for that login.

## Level Workflow

For each level:

1. Read the objectives at the top of the page.
2. Identify each separate network.
3. Configure only the editable fields.
4. Check IP addresses, subnet masks, gateways, and routes.
5. Click `Check again`.
6. Use the logs to understand any error.
7. When the level is valid, click `Get my config`.
8. Save the exported configuration file.
9. Move to the next level.

The logs at the bottom of the interface help locate routing or addressing mistakes. Useful messages include:

```text
destination IP reached
destination does not match any interface
packet accepted
private subnets not routed over internet
```

## Submission Requirements

The final submission must contain:

```text
10 exported configuration files
```

Rules:

- export one configuration file per level;
- place all 10 exported files at the root of the repository;
- use the `Get my config` button after each successful level;
- make sure the correct login was entered in the interface;
- only files present in the Git repository are evaluated.

Quick checklist:

| Requirement | Status |
| --- | --- |
| 10 levels solved | Required |
| 10 config files exported | Required |
| Config files at repository root | Required |
| Correct login used | Required |
| README available at repository root | Required |

## Method Used

For each level, I used the same method:

1. Identify all independent networks.
2. Calculate each network range from the IP address and subnet mask.
3. Exclude network and broadcast addresses.
4. Put directly connected interfaces in the same subnet.
5. Add a default gateway when a host must leave its local network.
6. Add router routes for remote networks.
7. Add Internet return routes when needed.
8. Check both the forward path and the return path.
9. Export the configuration only after the level is valid.

## Evaluation Notes

During the defense, three random levels must be completed in a limited amount of time.

External tools are not allowed during evaluation. A simple calculator such as `bc` is tolerated.

Important points to review before evaluation:

- subnet range calculation;
- usable host addresses;
- network and broadcast addresses;
- default gateways;
- route destination and next hop;
- return routes;
- private IPv4 ranges.

Private IPv4 ranges:

```text
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```

> [!NOTE]
> Private IPv4 ranges must not be routed over the Internet in NetPractice levels.

## Resources

Networking concepts studied during this project:

- TCP/IP addressing
- IPv4 subnetting
- CIDR notation
- subnet masks
- network addresses
- broadcast addresses
- default gateways
- routing tables
- routers
- switches
- OSI and TCP/IP layers

Useful references:

| Category | Resource |
| --- | --- |
| Binary | [Binaire 001](https://www.codequoi.com/binaire-001-compter-et-calculer-comme-un-ordinateur/) |
| Internet Architecture | [Architecture du réseau Internet](https://www.codequoi.com/architecture-du-reseau-internet/) |
| IPv4 & Routing | [IPv4, Routing & Subnet Masks](https://www.codequoi.com/adresses-ipv4-routage-et-masques-de-sous-reseau/) |
| Network Programming | [Socket Programming in C](https://www.codequoi.com/programmation-reseau-via-socket-en-c/) |
| IP Addressing Course | [Curso de Endereçamento IP](https://www.youtube.com/playlist?list=PLAp37wMSBouCU49LV0qFbItufigjYk-sp) |
| Network Fundamentals | [Network Fundamentals](https://www.youtube.com/playlist?list=PLDQaRcbiSnqF5U8ffMgZzS7fq1rHUI3Q8) |
| TCP/IP Model | [TCP/IP Model Explained](https://www.youtube.com/watch?v=OTwp3xtd4dg) |
| Project Subject | 42 NetPractice subject |

## AI Usage

AI was used as a documentation assistant to improve structure, wording, and explanations about subnetting and routing.

All submitted configuration files remain my responsibility.
