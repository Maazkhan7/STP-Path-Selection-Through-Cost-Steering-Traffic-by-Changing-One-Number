<div align="center">

# 🎛️ STP Path Selection Through Cost — Steering Traffic by Changing One Number

### Cisco Packet Tracer · Switching Series · Root Port Election and `spanning-tree cost`

![Cisco](https://img.shields.io/badge/Cisco-Packet%20Tracer-1BA0D7?style=for-the-badge&logo=cisco&logoColor=white)
![Protocol](https://img.shields.io/badge/Protocol-STP%20(802.1D)-orange?style=for-the-badge)
![Layer](https://img.shields.io/badge/OSI-Layer%202%20Switching-blueviolet?style=for-the-badge)
![Feature](https://img.shields.io/badge/Feature-Port%20Cost-yellow?style=for-the-badge)
![Switches](https://img.shields.io/badge/Switches-2%20x%20Catalyst%202950--24-success?style=for-the-badge)
![Status](https://img.shields.io/badge/Lab-Completed%20%E2%9C%85-brightgreen?style=for-the-badge)
![Level](https://img.shields.io/badge/Level-CCNA%20%2F%20CCNP%20SWITCH-darkred?style=for-the-badge)

**Two switches, two identical links, one active path.**
This lab shows why STP picked one link, then changes the port cost on a non-root switch to move traffic to the other link.

</div>

---

## 📑 Table of Contents

1. [Lab Objective](#-lab-objective)
2. [Topology](#-topology)
3. [STP Path Selection Rules](#-stp-path-selection-rules)
4. [Verification Stage by Stage](#-verification-stage-by-stage)
5. [Before vs After](#-before-vs-after)
6. [Why Change the Cost on the Non-Root Switch?](#-why-change-the-cost-on-the-non-root-switch)
7. [Configuration](#-configuration)
8. [Real-World Use](#-real-world-use)
9. [Key Takeaways](#-key-takeaways)
10. [Next Labs](#-next-labs)
11. [Author](#-author)

---

## 🎯 Lab Objective

| # | Question | Evidence |
|---|----------|----------|
| 1 | Which switch is the root bridge, and why? | `show spanning-tree` on Switch0 |
| 2 | With two equal links, which one becomes the root port, and which one is blocked? | `show spanning-tree` on Switch1 |
| 3 | Can we influence that choice by changing the cost? | `spanning-tree cost 18` on Switch1 Fa0/24 |
| 4 | Did the root port and the blocked port swap roles? | `show spanning-tree` again on Switch1 |

---

## 🗺️ Topology

```text
                    ┌────────────────────┐
                    │      Switch0       │
                    │   (ROOT BRIDGE)    │
                    │ 0005.5ED4.7649     │
                    └───┬────────────┬───┘
                    Fa0/23         Fa0/24
                        ║            ║        Two parallel links,
                        ║            ║        both cost 19
                    Fa0/23         Fa0/24
                    ┌───┴────────────┴───┐
                    │      Switch1       │
                    │ (NON-ROOT BRIDGE)  │
                    │ 0010.1175.15A6     │
                    └────────────────────┘
```

![Topology](images/topology.png)

| Device | Model | Bridge Priority | Bridge MAC | Role |
|--------|-------|:---------------:|------------|------|
| **Switch0** | Catalyst 2950-24 | 32769 (32768 + VLAN 1) | `0005.5ED4.7649` | **Root Bridge** |
| **Switch1** | Catalyst 2950-24 | 32769 (32768 + VLAN 1) | `0010.1175.15A6` | Non-root |

| Link | Switch0 Port | Switch1 Port | Default Cost |
|------|:------------:|:------------:|:------------:|
| Link 1 | Fa0/23 | Fa0/23 | 19 |
| Link 2 | Fa0/24 | Fa0/24 | 19 |

---

## 📐 STP Path Selection Rules

STP picks the **root port** (the best path toward the root bridge) by comparing, in order:

| Order | Tie-breaker | Winner |
|:-----:|-------------|--------|
| 1️⃣ | **Lowest root path cost** | The path with the smallest total cost |
| 2️⃣ | Lowest **sender** Bridge ID | The neighbor with the lowest ID |
| 3️⃣ | Lowest **sender** Port ID | The neighbor's lowest port priority + number |
| 4️⃣ | Lowest **local** Port ID | The switch's own lowest port number |

**Root bridge election:** both switches have priority 32769, so the **lowest MAC address** wins. `0005.5ED4.7649` (Switch0) is lower than `0010.1175.15A6` (Switch1), so **Switch0 is the root**.

---

## 🔍 Verification Stage by Stage

### ✅ Stage 1 — Switch0: The Root Bridge

```text
Switch0# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0005.5ED4.7649
             This bridge is the root
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0005.5ED4.7649

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/23           Desg FWD 19        128.23   P2p
Fa0/24           Desg FWD 19        128.24   P2p
```

**🔎 Analysis**

- 👑 `This bridge is the root` confirms Switch0 is the root bridge.
- 🟢 **All ports on the root bridge are Designated / Forwarding.** The root never blocks a port.

![Stage 1](images/01-switch0-root.png)

---

### ✅ Stage 2 — Switch1 BEFORE the Cost Change (Time `00:16:43`)

```text
Switch1# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0005.5ED4.7649
             Cost        19
             Port        23 (FastEthernet0/23)
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0010.1175.15A6

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/23           Root FWD 19        128.23   P2p      <-- ✅ root port
Fa0/24           Altn BLK 19        128.24   P2p      <-- 🔴 alternate (blocked)
```

**🔎 Analysis**

| Port | Role | State | Why |
|------|------|-------|-----|
| **Fa0/23** | Root | FWD | Best path to the root |
| **Fa0/24** | Alternate | BLK | Backup path, blocked to prevent a loop |

- Both paths cost **19**, so the root path cost is tied.
- The sender Bridge ID is the same (Switch0), so the next tie-breaker is the **sender port ID**. Switch0's Fa0/23 (`128.23`) is lower than Fa0/24 (`128.24`), so **Fa0/23 wins**.

> 💬 **Annotation in the lab:** *"Now I change the interface 24 cost."*

![Stage 2](images/02-switch1-before.png)

---

### ✅ Stage 3 — Changing the Cost on Switch1 Fa0/24 (Time `00:19:36`)

```text
Switch1# configure terminal
Switch1(config)# interface fastEthernet 0/24
Switch1(config-if)# spanning-tree cost 18
Switch1(config-if)# do wr
Building configuration...
[OK]
```

**🔎 Analysis**

- The default FastEthernet cost is **19**. Setting it to **18** makes the Fa0/24 path **cheaper**.
- STP recalculates immediately. The topology screenshot shows orange (non-forwarding) indicators while the ports transition.
- `do wr` saves the configuration so the change survives a reload.

> 💬 **Annotation in the lab:** *"Now I change the cost and you can see."*

![Stage 3](images/03-cost-change.png)

---

### ✅ Stage 4 — Switch1 AFTER the Cost Change (Time `00:21:23`)

```text
Switch1# show spanning-tree
VLAN0001
  Spanning tree enabled protocol ieee
  Root ID    Priority    32769
             Address     0005.5ED4.7649
             Cost        18                          <-- ⬇️ was 19
             Port        24 (FastEthernet0/24)       <-- 🔄 was Fa0/23
             Hello Time  2 sec  Max Age 20 sec  Forward Delay 15 sec

  Bridge ID  Priority    32769  (priority 32768 sys-id-ext 1)
             Address     0010.1175.15A6

Interface        Role Sts Cost      Prio.Nbr Type
---------------- ---- --- --------- -------- --------
Fa0/23           Altn BLK 19        128.23   P2p      <-- 🔴 now blocked
Fa0/24           Root FWD 18        128.24   P2p      <-- ✅ now root port
```

**🔎 Analysis**

| Port | Before | After |
|------|:------:|:-----:|
| **Fa0/23** | Root / FWD, cost 19 | **Alternate / BLK**, cost 19 |
| **Fa0/24** | Alternate / BLK, cost 19 | **Root / FWD**, cost **18** |
| **Root path cost** | 19 | **18** |

> 💬 **Annotation in the lab:** *"Now you can see the root FWD is Fa0/24."*

![Stage 4](images/04-switch1-after.png)

---

## 🔄 Before vs After

```text
 BEFORE                                   AFTER (spanning-tree cost 18 on Fa0/24)
 ──────                                   ───────────────────────────────────────
 Switch0 ═══ Fa0/23 ═══ Switch1           Switch0 ═══ Fa0/23 ═══ Switch1
          🟢 Root FWD (cost 19)                    🔴 Altn BLK (cost 19)

 Switch0 ═══ Fa0/24 ═══ Switch1           Switch0 ═══ Fa0/24 ═══ Switch1
          🔴 Altn BLK (cost 19)                    🟢 Root FWD (cost 18)
```

| Metric | Before | After |
|--------|:------:|:-----:|
| Active link | Fa0/23 | **Fa0/24** |
| Blocked link | Fa0/24 | **Fa0/23** |
| Root path cost | 19 | **18** |
| Decided by | Port ID tie-breaker | **Lowest cost** |

---

## 🧠 Why Change the Cost on the Non-Root Switch?

> 💬 **Annotation in the lab:** *"I change it on this switch even though it is a non-root switch, because cost only impacts the path in one direction."*

This is the key idea of the lab:

- 📥 A switch **adds the cost of its own receiving port** to the cost advertised by its neighbor, and that sum is its **root path cost**.
- The root bridge advertises a cost of **0**, so changing a port cost on **Switch0 (the root)** would **not change** what Switch1 calculates.
- To influence Switch1's choice of root port, change the cost **on Switch1**, on the port that **receives** the root's BPDUs.

| Where you change the cost | Effect on Switch1's root port choice |
|---------------------------|--------------------------------------|
| On **Switch1** (the receiving port) | ✅ Changes the choice |
| On **Switch0** (the root's port) | ❌ No effect on the cost |

> ℹ️ To influence the choice from the **sender** side you would use `spanning-tree port-priority` on Switch0 instead (tie-breaker 3 in the table above).

---

## 🛠️ Configuration

```bash
Switch1> enable
Switch1# configure terminal
Switch1(config)# interface fastEthernet 0/24
Switch1(config-if)# spanning-tree cost 18
Switch1(config-if)# end
Switch1# write memory
```

**Verify**

```bash
show spanning-tree
show spanning-tree interface fastEthernet 0/24
show spanning-tree interface fastEthernet 0/23
```

**Revert to the default**

```bash
Switch1(config)# interface fastEthernet 0/24
Switch1(config-if)# no spanning-tree cost
```

---

## 🌍 Real-World Use

| Scenario | How port cost helps |
|----------|---------------------|
| **Prefer a faster uplink** | Lower the cost on the 1 Gbps link so STP chooses it over a 100 Mbps link |
| **Keep traffic off a backup link** | Leave the backup link at a higher cost |
| **Predictable failover** | Know exactly which link is active and which one takes over |
| **Load sharing across VLANs** | Per-VLAN cost (`spanning-tree vlan <id> cost <value>`) lets different VLANs use different uplinks |

> ⚠️ **Maintenance note:** changing a cost can change the root port, and the newly selected port must go through the STP transition (Listening, Learning, Forwarding) before it forwards. Make this change in a maintenance window. See the link-failure labs for the timing.

---

## 🎓 Key Takeaways

1. 👑 **The lowest Bridge ID elects the root.** With equal priority, the lowest MAC wins (Switch0).
2. 💰 **The lowest root path cost wins the root port election.** Cost is the first and most important comparison.
3. 🔢 **With equal cost, STP falls back to tie-breakers:** sender Bridge ID, sender Port ID, then local Port ID.
4. 🔧 **`spanning-tree cost` overrides the default.** Changing 19 to 18 flipped the roles of Fa0/23 and Fa0/24.
5. ↔️ **Change the cost on the receiving (non-root) switch.** Costs set on the root bridge's ports do not alter the neighbor's calculation.
6. 🚫 **A blocked port stays ready as a backup.** Fa0/23 became the Alternate port, not a disabled one.
7. 💾 **Save the change** with `write memory`, or it is lost on reload.

---

## 🚀 Next Labs

- [ ] Capture `show spanning-tree` on **Switch0** after the change
- [ ] Use `spanning-tree port-priority` on the root to influence the same choice
- [ ] Per-VLAN cost for **load sharing** across two uplinks
- [ ] Fix the **root bridge** with `spanning-tree vlan 1 priority 4096`
- [ ] **EtherChannel** to use both links at once
- [ ] **Rapid PVST+** and **PortFast**

---

## 📸 Screenshots

**Switch0 still root**

![Switch0 still root](images/05-switch0-still-root.png)

---

## 👨‍💻 Author

<div align="center">

**Maaz Khan**
CCNA-Certified Network and NOC Engineer

[![LinkedIn](https://img.shields.io/badge/LinkedIn-maazkhanms-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/maazkhanms)
[![GitHub](https://img.shields.io/badge/GitHub-maazkhanms-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/maazkhanms)

⭐ If this lab helped you, give the repo a star!

`#CCNA` `#CCNP` `#STP` `#SpanningTree` `#PathSelection` `#PortCost` `#Switching` `#CiscoPacketTracer`

</div>
