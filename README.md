<div align="center">

# 🛡️ HSRP – First Hop Redundancy with Failover & Preemption
### Gateway Redundancy for Two VLANs using HSRP v2 – Cisco Packet Tracer

![Cisco](https://img.shields.io/badge/Cisco-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Packet Tracer](https://img.shields.io/badge/Packet%20Tracer-Lab-blue?style=for-the-badge)
![CCNP](https://img.shields.io/badge/CCNP-ENCOR-orange?style=for-the-badge)
![HSRP](https://img.shields.io/badge/FHRP-HSRP%20v2-red?style=for-the-badge)
![High Availability](https://img.shields.io/badge/High-Availability-green?style=for-the-badge)
![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)

</div>

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Objectives](#-objectives)
3. [Topology](#-topology)
4. [Addressing Plan](#-addressing-plan)
5. [Theory: How HSRP Works](#-theory-how-hsrp-works)
6. [Configuration](#-configuration)
7. [Stage-by-Stage Verification](#-stage-by-stage-verification)
8. [Failover & Failback Timeline](#-failover--failback-timeline)
9. [Key Takeaways](#-key-takeaways)
10. [Troubleshooting & Best Practices](#-troubleshooting--best-practices)
11. [Possible Improvements](#-possible-improvements)
12. [Files in this Repository](#-files-in-this-repository)
13. [Author](#-author)

---

## 🎯 Project Overview

A single default gateway is a **single point of failure**. If that router goes down, every host in the VLAN loses connectivity, even when a second router is available.

This lab solves that with **HSRP (Hot Standby Router Protocol) version 2**. Two Cisco **2911** routers (**HSRP-1** and **HSRP-2**) share a **virtual gateway IP and virtual MAC** for each VLAN. Hosts point to the virtual IP, and the routers decide between themselves which one answers.

| Item | Detail |
|---|---|
| Platform | Cisco Packet Tracer |
| Devices | 4 × Cisco 2911 (ISP, Side-2, HSRP-1, HSRP-2), 1 × 2950-24 switch, 4 × PC-PT |
| FHRP | HSRP **version 2**, group **1** |
| Active router | **HSRP-1** (priority **150**) |
| Standby router | **HSRP-2** (priority **110**) |
| Preemption | Enabled on both routers |
| Timers | `standby 1 timers 4 5` |
| VLANs | VLAN 30 (192.168.3.0/24) and VLAN 40 (192.168.4.0/24) |
| Routing | EIGRP AS 1 |
| Upstream | Side-2 router to ISP router (loopback simulates the internet) |

---

## 🎯 Objectives

- ✅ Configure router-on-a-stick with dot1Q sub-interfaces for VLAN 30 and VLAN 40
- ✅ Configure HSRP v2 with a virtual gateway IP per VLAN
- ✅ Control the Active role with priority (150 vs 110)
- ✅ Enable preemption so the higher priority router always takes the Active role back
- ✅ Verify roles, timers, virtual MAC and state changes from the CLI
- ✅ **Test failover** by shutting down the Active router's interface
- ✅ **Test failback** and confirm the preemption result

---

## 🗺️ Topology

```
                        L1 200.100.100.1
                              ◯
                              │
                         ┌────┴────┐
                         │   ISP   │  2911
                         └────┬────┘
                              │
                         ┌────┴────┐
                         │ Side-2  │  2911
                         └─┬─────┬─┘
                  10.1.1.0 │     │ 20.1.1.0
                 ┌─────────┘     └─────────┐
          ┌──────┴──────┐           ┌──────┴──────┐
          │   HSRP-1    │           │   HSRP-2    │
          │  2911       │           │  2911       │
          │ Priority 150│           │ Priority 110│
          │ ACTIVE      │           │ STANDBY     │
          └──────┬──────┘           └──────┬──────┘
                 │      Gi0/0 (trunk)      │
                 └───────────┬─────────────┘
                        ┌────┴────┐
                        │ Switch1 │  2950-24
                        └──┬───┬──┘
                 ┌─────────┘   └─────────┐
        VLAN 30 192.168.3.0/24    VLAN 40 192.168.4.0/24
          PC4        PC5            PC6        PC7

   Virtual gateways:  VLAN 30 → 192.168.3.1     VLAN 40 → 192.168.4.1
```

![Topology](HSRP-TOPOLOGY.png)

---

## 🧾 Addressing Plan

### Sub-interfaces and virtual gateways

| VLAN | Sub-interface | HSRP-1 (real IP) | HSRP-2 (real IP) | **Virtual IP (gateway)** |
|---|---|---|---|---|
| 30 | Gi0/0.30 (dot1Q 30) | 192.168.3.2/24 | 192.168.3.3/24 | **192.168.3.1** |
| 40 | Gi0/0.40 (dot1Q 40) | 192.168.4.2/24 | 192.168.4.3/24 | **192.168.4.1** |

### HSRP parameters

| Parameter | HSRP-1 | HSRP-2 |
|---|---|---|
| Group | 1 | 1 |
| Version | 2 | 2 |
| Priority | **150** | **110** |
| Preempt | Yes | Yes |
| Timers (hello / hold) | 4 / 5 | 4 / 5 |
| Role at start | **Active** | **Standby** |
| Virtual MAC | 0000.0C9F.F001 | 0000.0C9F.F001 |

### Other links

| Link | Network |
|---|---|
| Side-2 ↔ HSRP-1 | 10.1.1.0 |
| Side-2 ↔ HSRP-2 | 20.1.1.0 |
| ISP loopback (L1) | 200.100.100.1 |

---

## 📚 Theory: How HSRP Works

HSRP is Cisco's proprietary first hop redundancy protocol. Several routers appear to the hosts as **one virtual router**.

| Concept | Description |
|---|---|
| **Virtual IP** | The gateway address configured on every host |
| **Virtual MAC** | v1: `0000.0C07.ACxx` · **v2: `0000.0C9F.Fxxx`** (xxx = group number in hex) |
| **Active router** | Answers ARP for the virtual IP and forwards the traffic |
| **Standby router** | Monitors the Active router and takes over if it fails |
| **Priority** | Default 100, range 0–255. The highest priority wins. A tie goes to the highest real IP. |
| **Preempt** | Lets a higher-priority router take the Active role back. It is **off by default**. |
| **Hello / Hold** | Hellos are sent every hello interval. If no hello arrives within the hold time, the peer is declared dead. |
| **Transport** | v2 uses multicast 224.0.0.102, UDP 1985 |

**Router states:** Initial → Learn → Listen → Speak → **Standby** → **Active**

**Why this lab uses version 2:** it supports a larger group range (0–4095), a millisecond timer option and IPv6, and the virtual MAC format shown in the verification below.

---

## ⚙️ Configuration

### 🔹 HSRP-1 (Active, priority 150)

```cisco
! ---- VLAN 30 gateway ----
HSRP-1(config)# interface gigabitEthernet 0/0.30
HSRP-1(config-subif)# encapsulation dot1Q 30
HSRP-1(config-subif)# ip address 192.168.3.2 255.255.255.0
HSRP-1(config-subif)# standby version 2
HSRP-1(config-subif)# standby 1 ip 192.168.3.1
HSRP-1(config-subif)# standby 1 priority 150
HSRP-1(config-subif)# standby 1 preempt
HSRP-1(config-subif)# standby 1 timers 4 5

! ---- VLAN 40 gateway ----
HSRP-1(config)# interface gigabitEthernet 0/0.40
HSRP-1(config-subif)# encapsulation dot1Q 40
HSRP-1(config-subif)# ip address 192.168.4.2 255.255.255.0
HSRP-1(config-subif)# standby version 2
HSRP-1(config-subif)# standby 1 ip 192.168.4.1
HSRP-1(config-subif)# standby 1 priority 150
HSRP-1(config-subif)# standby 1 preempt
HSRP-1(config-subif)# standby 1 timers 4 5
```

### 🔹 HSRP-2 (Standby, priority 110)

```cisco
! ---- VLAN 30 gateway ----
HSRP-2(config)# interface gigabitEthernet 0/0.30
HSRP-2(config-subif)# encapsulation dot1Q 30
HSRP-2(config-subif)# ip address 192.168.3.3 255.255.255.0
HSRP-2(config-subif)# standby version 2
HSRP-2(config-subif)# standby 1 ip 192.168.3.1
HSRP-2(config-subif)# standby 1 priority 110
HSRP-2(config-subif)# standby 1 preempt
HSRP-2(config-subif)# standby 1 timers 4 5

! ---- VLAN 40 gateway ----
HSRP-2(config)# interface gigabitEthernet 0/0.40
HSRP-2(config-subif)# encapsulation dot1Q 40
HSRP-2(config-subif)# ip address 192.168.4.3 255.255.255.0
HSRP-2(config-subif)# standby version 2
HSRP-2(config-subif)# standby 1 ip 192.168.4.1
HSRP-2(config-subif)# standby 1 priority 110
HSRP-2(config-subif)# standby 1 preempt
HSRP-2(config-subif)# standby 1 timers 4 5
```

> 💡 Set `standby version 2` **before** the other `standby` commands on a sub-interface. Changing the version later resets the group.

### 🔹 End devices

| Device | VLAN | Default Gateway |
|---|---|---|
| PC4, PC5 | 30 | **192.168.3.1** (virtual IP) |
| PC6, PC7 | 40 | **192.168.4.1** (virtual IP) |

> The hosts never use the real router IPs (.2 and .3). They only know the virtual IP.

---

## ✅ Stage-by-Stage Verification

### 🧪 Stage 1: Check HSRP-1 (summary)

```text
HSRP-1#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         1    150 P Active   local           192.168.3.3     192.168.3.1
Gig         1    150 P Active   local           192.168.4.3     192.168.4.1
```

| Column | Meaning |
|---|---|
| `Pri 150` | HSRP-1 has the higher priority |
| `P` | **Preemption** is configured |
| `State Active` | HSRP-1 is forwarding for **both** VLANs |
| `Active local` | The Active router is this router |
| `Standby 192.168.3.3 / 192.168.4.3` | HSRP-2 is the Standby for each VLAN |
| `Virtual IP` | The gateway addresses used by the PCs |

---

### 🧪 Stage 2: Detailed view of HSRP-1

```text
HSRP-1#show standby gigabitEthernet 0/0.30
GigabitEthernet0/0.30 - Group 1 (version 2)
  State is Active
    35 state changes, last state change 01:00:32
  Virtual IP address is 192.168.3.1
  Active virtual MAC address is 0000.0C9F.F001
    Local virtual MAC address is 0000.0C9F.F001 (v2 default)
  Hello time 4 sec (cfgd 3 sec), hold time 5 sec (cfgd 10 sec)
    Next hello sent in 1.134 secs
  Preemption enabled
  Active router is local
  Standby router is 192.168.3.3, priority 110 (expires in 3 sec)
  Priority 150 (configured 150)
  Group name is hsrp-Gig-1 (default)

HSRP-1#show standby gigabitEthernet 0/0.40
GigabitEthernet0/0.40 - Group 1 (version 2)
  State is Active
    30 state changes, last state change 01:00:10
  Virtual IP address is 192.168.4.1
  Active virtual MAC address is 0000.0C9F.F001
  Hello time 4 sec, hold time 5 sec
  Preemption enabled
  Active router is local
  Standby router is 192.168.4.3, priority 110 (expires in 2 sec)
  Priority 150 (configured 150)
```

| Line | Meaning |
|---|---|
| `(version 2)` | HSRP v2 is active on the sub-interface |
| `State is Active` | HSRP-1 owns the virtual IP |
| `Active virtual MAC 0000.0C9F.F001` | v2 format: `0000.0C9F.Fxxx`, here group 1 |
| `Preemption enabled` | A recovered higher-priority router takes the role back |
| `Standby router is 192.168.3.3, priority 110` | HSRP-2 is known and healthy |
| `(expires in 3 sec)` | Countdown to the next expected hello from the Standby |
| `Group name hsrp-Gig-1` | Default group name |
| `35 / 30 state changes` | Counters from the Packet Tracer session, including earlier tests |

> 📝 **Timer observation:** on Gi0/0.30 the operational hello/hold (4/5) differs from the "cfgd" value shown (3/10), while Gi0/0.40 shows 4/5 cleanly. Packet Tracer HSRP timer learning can show this mismatch. After configuring, re-apply `standby 1 timers 4 5` on **both** routers and re-check.

---

### 🧪 Stage 3: Check HSRP-2 (summary)

```text
HSRP-2#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         1    110 P Standby  192.168.3.2     local           192.168.3.1
Gig         1    110 P Standby  192.168.4.2     local           192.168.4.1
```

| Column | Meaning |
|---|---|
| `Pri 110` | Lower priority than HSRP-1 |
| `State Standby` | Ready to take over |
| `Active 192.168.3.2 / 192.168.4.2` | The real IPs of HSRP-1 |
| `Standby local` | This router is the Standby |

✅ **Result:** HSRP-1 and HSRP-2 agree on their roles. The election is correct.

---

### 🧪 Stage 4: Detailed view of HSRP-2

```text
HSRP-2#show standby gigabitEthernet 0/0.30
GigabitEthernet0/0.30 - Group 1 (version 2)
  State is Standby
    19 state changes, last state change 01:00:51
  Virtual IP address is 192.168.3.1
  Active virtual MAC address is 0000.0C9F.F001
  Hello time 3 sec (cfgd 4 sec), hold time 10 sec (cfgd 5 sec)
  Preemption enabled
  Active router is 192.168.3.2, priority 150 (expires in 8 sec)
    MAC address is 0000.0C9F.F001
  Standby router is local
  Priority 110 (configured 110)

HSRP-2#show standby gigabitEthernet 0/0.40
GigabitEthernet0/0.40 - Group 1 (version 2)
  State is Standby
  Virtual IP address is 192.168.4.1
  Active router is 192.168.4.2, priority 150 (expires in 2 sec)
    MAC address is 0000.0C9F.F001
  Standby router is local
  Priority 110 (configured 110)
```

| Line | Meaning |
|---|---|
| `State is Standby` | Waiting to take over |
| `Active router is 192.168.3.2, priority 150` | HSRP-2 sees HSRP-1 as the Active router |
| `MAC address is 0000.0C9F.F001` | The same virtual MAC: this is what the PCs ARP for |

---

### 🧪 Stage 5: Failover test: shut down the Active router's LAN interface

```text
HSRP-1(config)#interface gigabitEthernet 0/0
HSRP-1(config-if)#shutdown

%LINK-5-CHANGED: Interface GigabitEthernet0/0, changed state to administratively down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0, changed state to down
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.30, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.30, changed state to down
%DUAL-5-NBRCHANGE: IP-EIGRP 1: Neighbor 192.168.3.3 (GigabitEthernet0/0.30) is down: interface down
%LINK-3-UPDOWN: Interface GigabitEthernet0/0.40, changed state to down
%LINEPROTO-5-UPDOWN: Line protocol on Interface GigabitEthernet0/0.40, changed state to down
%DUAL-5-NBRCHANGE: IP-EIGRP 1: Neighbor 192.168.4.3 (GigabitEthernet0/0.40) is down: interface down
```

| Event | Meaning |
|---|---|
| Gi0/0 administratively down | Simulates the failure of the Active router's LAN side |
| Both sub-interfaces go down | The parent interface carries both VLANs |
| EIGRP neighbors 192.168.3.3 and 192.168.4.3 down | The EIGRP adjacencies with HSRP-2 were lost with the interface |

---

### 🧪 Stage 6: HSRP-2 takes over (summary)

```text
HSRP-2#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         1    110 P Active   local           unknown         192.168.3.1
Gig         1    110 P Active   local           unknown         192.168.4.1
```

| Column | Meaning |
|---|---|
| `State Active` | ✅ HSRP-2 is now the Active router for both VLANs |
| `Active local` | HSRP-2 now answers for the virtual IPs |
| `Standby unknown` | No Standby router exists while HSRP-1 is down |

✅ **Failover succeeded.** The hosts keep the same gateway (the virtual IP). Only the router behind it changed.

---

### 🧪 Stage 7: Detailed view after failover

```text
HSRP-2#show standby gigabitEthernet 0/0.30
GigabitEthernet0/0.30 - Group 1 (version 2)
  State is Active
    20 state changes, last state change 01:06:37
  Virtual IP address is 192.168.3.1
  Active virtual MAC address is 0000.0C9F.F001
  Preemption enabled
  Active router is local
  Standby router is unknown, priority 150
  Priority 110 (configured 110)

HSRP-2#show standby gigabitEthernet 0/0.40
GigabitEthernet0/0.40 - Group 1 (version 2)
  State is Active
    20 state changes, last state change 01:06:33
  Virtual IP address is 192.168.4.1
  Active router is local
  Standby router is unknown, priority 150
  Priority 110 (configured 110)
```

| Line | Meaning |
|---|---|
| `State is Active` | HSRP-2 owns both virtual IPs |
| `last state change 01:06:37 / 01:06:33` | The takeover time, a few minutes after the earlier stage |
| `Active virtual MAC 0000.0C9F.F001` | The **same** virtual MAC. Clients do not need to re-ARP. |
| `Standby router is unknown` | The failed router is no longer seen |

---

### 🧪 Stage 8: Failback: HSRP-1 returns and preempts

```text
HSRP-2#show standby brief
                     P indicates configured to preempt.
                     |
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Gig         1    110 P Standby  192.168.3.2     local           192.168.3.1
Gig         1    110 P Standby  192.168.4.2     local           192.168.4.1
```

| Column | Meaning |
|---|---|
| `State Standby` | HSRP-2 stepped back down |
| `Active 192.168.3.2 / 192.168.4.2` | HSRP-1 (priority 150) is Active again |

✅ **Failback succeeded.** Because `preempt` is on HSRP-1 and its priority (150) is higher than HSRP-2 (110), it took the Active role back automatically. Without `preempt`, HSRP-2 would have stayed Active.

---

## ⏱️ Failover & Failback Timeline

| Step | Event | HSRP-1 | HSRP-2 |
|---|---|---|---|
| 1 | Normal operation | **Active** (150) | **Standby** (110) |
| 2 | `shutdown` on HSRP-1 Gi0/0 | Down | Detects missing hellos |
| 3 | Hold timer expires | Down | **Active**, Standby unknown |
| 4 | Hosts keep using the virtual IP and virtual MAC | Down | **Active** |
| 5 | HSRP-1 interface restored | Up, higher priority | Active |
| 6 | Preemption | **Active** (150) | **Standby** (110) |

---

## 🏆 Key Takeaways

| # | Takeaway |
|---|---|
| 1 | HSRP hides two routers behind **one virtual IP and one virtual MAC**. |
| 2 | Hosts never change their gateway setting during a failure. |
| 3 | The **highest priority** becomes Active. A tie goes to the highest real IP. |
| 4 | **Preempt is off by default.** Without it, a recovered router stays Standby. |
| 5 | HSRP v2 uses virtual MAC `0000.0C9F.Fxxx`, here `0000.0C9F.F001` for group 1. |
| 6 | On sub-interfaces, each VLAN has its own HSRP instance and its own virtual IP. |
| 7 | `show standby brief` is the fastest check. `show standby <interface>` gives the details. |
| 8 | Always **test failover and failback**. A redundancy design is only proven when it is broken on purpose. |

---

## 🛠️ Troubleshooting & Best Practices

| Problem | Likely Cause | Fix |
|---|---|---|
| Both routers show **Active** | Hellos are not passing (VLAN or trunk issue, ACL, version mismatch) | Check the switch trunk, the sub-interface VLAN IDs and `standby version` on both routers |
| Standby shows **unknown** | The peer is down or not reachable | Check the peer interface and the Layer 2 path |
| Recovered router stays Standby | `preempt` missing | Add `standby 1 preempt` |
| Frequent state changes | Hold time too close to hello time, or unstable links | Use a hold time of at least 3 × hello |
| Virtual IP not answering | Wrong group number or virtual IP on one router | Compare `show standby` on both routers |
| Timers differ from configured | Timer mismatch or learned timers | Re-apply the same `standby 1 timers` on both routers |
| Hosts cannot leave the VLAN | Gateway on the PC set to a real IP or a wrong address | Use the **virtual IP** as the gateway |

**Best practices**
- Match the HSRP version, group number, virtual IP and timers on both routers.
- Keep the hold time at 3 × hello or more. This lab uses hello 4 and hold 5 to show the command, but the default 3/10 or 1/3 is safer.
- Use `standby 1 preempt delay minimum <seconds>` so a recovering router has time to learn its routes before it takes over.
- Use interface or object **tracking** so a failed uplink also lowers the priority.
- Enable authentication on HSRP groups in production.

---

## 🚀 Possible Improvements

| Idea | Benefit |
|---|---|
| **Load sharing:** make HSRP-2 Active for VLAN 40 (priority 150 on Gi0/0.40) | Today HSRP-1 forwards for both VLANs and HSRP-2 sits idle |
| **Interface tracking** with `standby 1 track` on the uplink | Failover also happens if the link toward Side-2 fails, not only the LAN side |
| **Preempt delay** | Smoother failback |
| **HSRP authentication** | Blocks rogue HSRP speakers |
| Compare with **VRRP** and **GLBP** | Understand the other FHRPs |

---

## 📁 Files in this Repository

| File | Description |
|---|---|
| `HSRP.pkt` | Packet Tracer lab file |
| `HSRP-TOPOLOGY.png` | Topology with configurations |
| `HSRP-1.png` … `HSRP-8.png` | CLI verification screenshots |
| `README.md` | This documentation |

---

## 👤 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network & NOC Engineer

![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white)

⭐ If this lab helped you, please star the repository!

</div>
