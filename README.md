
# Horizon University Campus Network — Enterprise Topology (Cisco Packet Tracer)
# Campus-Network-Design-Packet-Tracer

An enterprise multi-area campus network designed and implemented in **Cisco Packet Tracer** (`R1–R13`, Networks `A–K`) for the **Computer Networks Lab (Fall 2026)** project. The topology interconnects three distinct routing domains using VLSM addressing, multi-area OSPF, RIPv2, mutual route redistribution, centralized DHCP with relay agents, PAT (NAT overload), Extended ACLs, and internal SMTP/POP3 email services[cite: 22, 24, 29, 31, 33, 35].

---

## Repository Contents

* `Campus_Network_Topology.pkt` — Saved Cisco Packet Tracer simulation file (`R1–R13`, switches, PCs, Web Server, Mail Server, and DHCP Server)[cite: 22, 27].
* `Campus_Network_Topology.pdf` — Complete project report including the VLSM addressing tables, routing configurations, and verification screenshots[cite: 22].

---

## Network Architecture

| Routing Block | Campus Role | Routers | Subnets / LANs | Key Services & Protocols |
| :--- | :--- | :--- | :--- | :--- |
| **OSPF Area 1** | Main Campus | `R1–R4` (Border: `R5`) | Networks `A, B, C, D` | OSPF Area 1 (`process 1`), DHCP Relay (`ip helper-address`), Mail Server (`Server0` at `10.13.1.2`)[cite: 22, 24, 29] |
| **OSPF Area 2** | Research Campus | `R6–R9` (Border: `R10`) | Networks `E, F, G, H` | OSPF Area 2 (`process 2`), Static host addressing, Web Server (`Server1` at `10.13.0.2`), Extended ACL (`BLOCK_WEB` on `R9`)[cite: 22, 24, 33] |
| **RIPv2 & NAT** | Data Centre & Student Residence | `R11–R13` | Networks `I, J, K` | RIPv2 (`no auto-summary`), DHCP Server (`Server2` at `10.13.4.2`), DHCP Relay (`R11`), PAT / NAT Overload (`R13` for Network `J`)[cite: 22, 24, 29, 31] |
| **Redistribution** | Inter-Domain Borders | `R5`, `R10` | `/30` WAN Links | Two-way redistribution between OSPF (`subnets`) and RIPv2 (`metric 2`)[cite: 24] |

---

## VLSM Addressing Plan

* **Assigned Main IP Block:** `10.13.0.0/16` (LANs `A–I`, `K`, and 18 `/30` router-to-router links)[cite: 22]
* **Assigned Private IP Block:** `192.168.157.0/24` → `192.168.157.0/26` (Network `J` behind NAT on `R13`)[cite: 22, 23]

| Network | Block | Req. Hosts | Subnet Address | Subnet Mask | Gateway (Router) | Host Addressing |
| :--- | :--- | :---: | :--- | :--- | :--- | :--- |
| **Network H** | OSPF Area 2 | 239 | `10.13.0.0/24` | `255.255.255.0` | `10.13.0.1` (`R9`) | Static (`Server1`: `10.13.0.2`, `PC12`: `10.13.0.3`)[cite: 22, 24] |
| **Network C** | OSPF Area 1 | 219 | `10.13.1.0/24` | `255.255.255.0` | `10.13.1.1` (`R3`) | DHCP (`Server0` static at `10.13.1.2`)[cite: 22, 24, 29] |
| **Network D** | OSPF Area 1 | 152 | `10.13.2.0/24` | `255.255.255.0` | `10.13.2.1` (`R4`) | DHCP[cite: 22, 29] |
| **Network F** | OSPF Area 2 | 134 | `10.13.3.0/24` | `255.255.255.0` | `10.13.3.1` (`R7`) | Static (`PC10`: `.2`, `PC11`: `.3`)[cite: 23, 24] |
| **Network K** | RIPv2 | 57 | `10.13.4.0/26` | `255.255.255.192` | `10.13.4.1` (`R12`) | DHCP (`Server2` static at `10.13.4.2`)[cite: 23, 24, 29] |
| **Network A** | OSPF Area 1 | 55 | `10.13.4.64/26` | `255.255.255.192` | `10.13.4.65` (`R1`) | DHCP (`PC0`: `.70`, `PC1`: `.71`)[cite: 23, 30, 31] |
| **Network I** | RIPv2 | 53 | `10.13.4.128/26` | `255.255.255.192` | `10.13.4.129` (`R11`) | DHCP[cite: 23, 29] |
| **Network G** | OSPF Area 2 | 26 | `10.13.4.192/27` | `255.255.255.224` | `10.13.4.193` (`R8`) | Static (`PC13`: `.194`, `PC14`: `.195`)[cite: 23, 24] |
| **Network E** | OSPF Area 2 | 22 | `10.13.4.224/27` | `255.255.255.224` | `10.13.4.225` (`R6`) | Static (`PC8`: `.226`, `PC9`: `.227`)[cite: 23, 24] |
| **Network B** | OSPF Area 1 | 16 | `10.13.5.0/27` | `255.255.255.224` | `10.13.5.1` (`R2`) | DHCP[cite: 23, 29] |
| **Network J** | RIPv2 (NAT) | 49 | `192.168.157.0/26` | `255.255.255.192` | `192.168.157.1` (`R13`) | Static (`PC17`: `.2`, `PC18`: `.3`)[cite: 23, 24] |
| **WAN Links (L1–L18)** | All Blocks | 2 each | `10.13.5.32/30` – `10.13.5.100/30` | `255.255.255.252` | Point-to-Point | 18 `/30` router-to-router links[cite: 23] |
| **NAT Pool** | `R13` PAT | 2 | `10.13.5.104/30` | `255.255.255.252` | `Null0` static route on `R13` | `10.13.5.105 – 10.13.5.106`[cite: 24, 31, 32] |

---

## Key Configurations & Features

1. **Multi-Area OSPF, RIPv2 & Mutual Redistribution:**
   * **OSPF Area 1** (`router ospf 1`) on `R1–R5` and **OSPF Area 2** (`router ospf 2`) on `R6–R10` with exact inverse wildcard masks[cite: 24].
   * **RIPv2** (`version 2`, `no auto-summary`) on `R11–R13`, `R5`, and `R10`, with `passive-interface FastEthernet9/0` on `R13`[cite: 24].
   * Two-way redistribution on `R5` and `R10` (`redistribute rip subnets` in OSPF; `redistribute ospf <id> metric 2` in RIP)[cite: 24].
2. **Centralized DHCP & Relay (`ip helper-address`):**
   * `Server2` (`10.13.4.2`) hosts separate DHCP pools (`Pool_A`, `Pool_B`, `Pool_C`, `Pool_D`, `Pool_I`, `Pool_K`) excluding gateway and static server addresses[cite: 28, 29].
   * `ip helper-address 10.13.4.2` configured on `FastEthernet9/0` of `R1, R2, R3, R4,` and `R11`[cite: 29].
3. **PAT / NAT Overload (`R13`):**
   * `FastEthernet9/0` configured as `ip nat inside`; `FastEthernet6/0`, `7/0`, and `8/0` configured as `ip nat outside`[cite: 31].
   * Standard ACL `10` (`permit 192.168.157.0 0.0.0.63`) overloaded onto `NAT_POOL` (`10.13.5.105–10.13.5.106`), backed by a `Null0` static route (`ip route 10.13.5.104 255.255.255.252 Null0`) redistributed into RIP for return-path routing[cite: 31, 32].
4. **Extended ACL Security (`BLOCK_WEB` on `R9`):**
   * Applied outbound on `R9 FastEthernet9/0` to protect `Server1` (`10.13.0.2`)[cite: 33]:
     ```ios
     ip access-list extended BLOCK_WEB
      deny ip host 10.13.4.70 host 10.13.0.2
      deny ip 10.13.2.0 0.0.0.255 host 10.13.0.2
      permit ip any any
     ```
   * Blocks `PC0` (`10.13.4.70` in Network A) and all of Network D (`10.13.2.0/24`) from accessing the Web Server while permitting `PC1` (`10.13.4.71`) and all other campus hosts[cite: 33, 34].
5. **Area 1 Email Service (`horizon.edu.pk`):**
   * SMTP and POP3 enabled on `Server0` (`10.13.1.2`) with accounts configured across Area 1 (`pca0`, `pca1`, `pcb2`, `pcb3`, `pcc6`, `pcd4`, `pcd5`)[cite: 35, 36].

---

## Verification Commands

```ios
show ip interface brief
show ip ospf neighbor
show ip route
show ip protocols
show ip nat translations
show access-lists
