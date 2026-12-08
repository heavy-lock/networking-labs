# HEAVYLOCK — Networking Lab 02: IPv4 Addressing and Subnetting

🇫🇷 [Lire la version française](README.fr.md)

> [!NOTE]
> **Level:** beginner · **Estimated time:** 1.5 to 2 hours · **Environment:** Ubuntu 22.04 / 24.04, Debian 12 / 13

**UNDERSTAND → EXPERIMENT → BREAK → TROUBLESHOOT**

## 🎯 Lab objective

You will build three independent IPv4 networks with three machines each, to practice:

- IPv4 addresses and subnet masks;
- network and broadcast addresses;
- MAC addresses;
- communication between machines on the same network;
- problems caused by a wrong IP address or a wrong mask.

You will also trigger errors on purpose to understand why some communications work and others fail.

> [!IMPORTANT]
> **Do not be intimidated by the number of commands.** You only need to understand how to configure **PC1**. The eight other machines follow the same principle: only the names, bridges and addresses change. The goal is not to memorize the commands, but to understand what they do.

## ⭐ The essentials of this lab

1. The **mask** determines what a machine considers to be its local network.
2. The **network address** identifies the subnet, the **broadcast** targets all its hosts.
3. On a local network, **ARP** finds the MAC address matching an IPv4 address.
4. Two machines must **agree on their network** to communicate directly.
5. To reach another network, you need a **route**, usually through a router.

## 🧭 Lab overview

| Phase | Parts | What you do |
|---|---|---|
| **UNDERSTAND** | 1 to 2 | You prepare your machine and read the diagram. |
| **EXPERIMENT** | 3 to 8 | You build the networks and test communication. |
| **BREAK** | 9 and 10 | You trigger two errors. |
| **TROUBLESHOOT** | 11 | You calculate your own network configuration. |
| **End** | 12 | You clean up the lab. |

**Legend:** 🧪 command to run · 👀 possible result · 🧠 understand · ✅ remember

---

# 🧠 UNDERSTAND

## 1. Requirements

| Package | Role |
|---|---|
| `iproute2` | Interfaces, bridges and namespaces. |
| `iputils-ping` | Connectivity testing. |

🧪 **If needed:**

```bash
sudo apt update
sudo apt install iproute2 iputils-ping
```

No virtual machine is needed: Linux *network namespaces* simulate our nine machines.

> [!WARNING]
> Preferably use a test machine. If **Docker** or a firewall is active on the host, bridge traffic may be filtered and `ping` may fail even though your configuration is correct.

## 2. Understanding the network diagram

<!-- Insert your diagram image here -->

| Network | Bridge | Machine | IPv4 address |
|---|---|---|---|
| 1 — `192.168.10.0/24` | `br1` | PC1 | `192.168.10.10/24` |
| | | PC2 | `192.168.10.20/24` |
| | | PC3 | `192.168.10.30/24` |
| 2 — `192.168.20.0/24` | `br2` | PC4 | `192.168.20.10/24` |
| | | PC5 | `192.168.20.20/24` |
| | | PC6 | `192.168.20.30/24` |
| 3 — `192.168.30.0/24` | `br3` | PC7 | `192.168.30.10/24` |
| | | PC8 | `192.168.30.20/24` |
| | | PC9 | `192.168.30.30/24` |

| Element | Role |
|---|---|
| **Linux Host** | Your real computer. It hosts the machines and the bridges. |
| **Network namespace** | Isolated network environment, with its own interfaces, addresses and routes. One namespace = one machine. |
| **Bridge** | Virtual Ethernet switch connecting interfaces in the same segment. |
| **veth pair** | Virtual Ethernet cable with two ends. For PC1: `p1` stays on the host (attached to `br1`), `eth0` is inside PC1. |

> [!NOTE]
> **A bridge is not a router.** A bridge connects machines on the same Ethernet segment. A router lets different IP networks communicate. Here there are three bridges and **no router**: this is intentional.

---

# 🧪 EXPERIMENT

## 3. Create the bridges

🧪 **Run:**

```bash
sudo ip link add br1 type bridge
sudo ip link add br2 type bridge
sudo ip link add br3 type bridge

sudo ip link set br1 up
sudo ip link set br2 up
sudo ip link set br3 up
```

🧠 `ip link add ... type bridge` creates a bridge; `ip link set ... up` enables it.

🧪 **Check:**

```bash
ip -br link show type bridge
```

👀 The three bridges appear with `UP` between the `<...>` brackets. The state column may show `DOWN` while no machine is connected: this is normal.

## 4. Create the nine machines

🧪 **Run:**

```bash
sudo ip netns add pc1
sudo ip netns add pc2
sudo ip netns add pc3
sudo ip netns add pc4
sudo ip netns add pc5
sudo ip netns add pc6
sudo ip netns add pc7
sudo ip netns add pc8
sudo ip netns add pc9
```

🧪 **Check:**

```bash
ip netns list
```

👀 You should see all nine machines.

## 5. Connect the machines to the bridges

### Understand it with PC1

🧪 **Run:**

```bash
sudo ip link add p1 type veth peer name eth0 netns pc1
sudo ip link set p1 master br1
sudo ip link set p1 up
sudo ip -n pc1 link set lo up
sudo ip -n pc1 link set eth0 up
```

| Command | What it does |
|---|---|
| `ip link add p1 ... netns pc1` | Creates the virtual cable: `p1` on the host, `eth0` directly inside PC1. |
| `ip link set p1 master br1` | Plugs `p1` into bridge `br1`. |
| `ip link set p1 up` | Enables the host side. |
| `ip -n pc1 link set ... up` | Enables `lo` and `eth0` inside PC1. |

> [!TIP]
> Why create `eth0` directly inside PC1? Your host (often a VPS) may already have an `eth0` interface. This avoids a name conflict.

### The eight other machines

PC2 and PC3 go on `br1`, PC4 to PC6 on `br2`, PC7 to PC9 on `br3`.

<details>
<summary>🧪 <b>Show the commands for PC2 to PC9</b></summary>

```bash
# PC2 -> br1
sudo ip link add p2 type veth peer name eth0 netns pc2
sudo ip link set p2 master br1
sudo ip link set p2 up
sudo ip -n pc2 link set lo up
sudo ip -n pc2 link set eth0 up

# PC3 -> br1
sudo ip link add p3 type veth peer name eth0 netns pc3
sudo ip link set p3 master br1
sudo ip link set p3 up
sudo ip -n pc3 link set lo up
sudo ip -n pc3 link set eth0 up

# PC4 -> br2
sudo ip link add p4 type veth peer name eth0 netns pc4
sudo ip link set p4 master br2
sudo ip link set p4 up
sudo ip -n pc4 link set lo up
sudo ip -n pc4 link set eth0 up

# PC5 -> br2
sudo ip link add p5 type veth peer name eth0 netns pc5
sudo ip link set p5 master br2
sudo ip link set p5 up
sudo ip -n pc5 link set lo up
sudo ip -n pc5 link set eth0 up

# PC6 -> br2
sudo ip link add p6 type veth peer name eth0 netns pc6
sudo ip link set p6 master br2
sudo ip link set p6 up
sudo ip -n pc6 link set lo up
sudo ip -n pc6 link set eth0 up

# PC7 -> br3
sudo ip link add p7 type veth peer name eth0 netns pc7
sudo ip link set p7 master br3
sudo ip link set p7 up
sudo ip -n pc7 link set lo up
sudo ip -n pc7 link set eth0 up

# PC8 -> br3
sudo ip link add p8 type veth peer name eth0 netns pc8
sudo ip link set p8 master br3
sudo ip link set p8 up
sudo ip -n pc8 link set lo up
sudo ip -n pc8 link set eth0 up

# PC9 -> br3
sudo ip link add p9 type veth peer name eth0 netns pc9
sudo ip link set p9 master br3
sudo ip link set p9 up
sudo ip -n pc9 link set lo up
sudo ip -n pc9 link set eth0 up
```

</details>

## 6. Assign the MAC addresses

A MAC address identifies an interface at the Ethernet level. To talk to a neighbor, a machine must know its MAC address: in IPv4, that is the job of ARP.

Linux normally assigns MAC addresses automatically. Here we set them ourselves to get readable, distinct values. Two identical MAC addresses on the same segment can break communication.

🧠 For PC1: `-n pc1` targets its namespace, `link set eth0 address` changes the MAC of its interface.

🧪 **Run:**

```bash
# Network 1
sudo ip -n pc1 link set eth0 address 02:00:00:00:10:01
sudo ip -n pc2 link set eth0 address 02:00:00:00:10:02
sudo ip -n pc3 link set eth0 address 02:00:00:00:10:03
# Network 2
sudo ip -n pc4 link set eth0 address 02:00:00:00:20:01
sudo ip -n pc5 link set eth0 address 02:00:00:00:20:02
sudo ip -n pc6 link set eth0 address 02:00:00:00:20:03
# Network 3
sudo ip -n pc7 link set eth0 address 02:00:00:00:30:01
sudo ip -n pc8 link set eth0 address 02:00:00:00:30:02
sudo ip -n pc9 link set eth0 address 02:00:00:00:30:03
```

🧪 **Check:**

```bash
sudo ip -n pc1 -br link
sudo ip -n pc2 -br link
sudo ip -n pc3 -br link
```

👀 The MAC addresses must be different.

## 7. Assign the IPv4 addresses

### Understand it with PC1

🧪 **Run:**

```bash
sudo ip -n pc1 addr add 192.168.10.10/24 dev eth0
```

🧠 `addr add` adds an address, `dev eth0` names the interface. The `/24` prefix means the first 24 bits are the network part.

| Information | Value for PC1 |
|---|---|
| IP address | `192.168.10.10` |
| Prefix / mask | `/24` = `255.255.255.0` |
| Network address | `192.168.10.0` |
| Usable addresses | `192.168.10.1` to `192.168.10.254` |
| Broadcast | `192.168.10.255` |

### The eight other machines

🧪 **Run:**

```bash
# Network 1
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
sudo ip -n pc3 addr add 192.168.10.30/24 dev eth0
# Network 2
sudo ip -n pc4 addr add 192.168.20.10/24 dev eth0
sudo ip -n pc5 addr add 192.168.20.20/24 dev eth0
sudo ip -n pc6 addr add 192.168.20.30/24 dev eth0
# Network 3
sudo ip -n pc7 addr add 192.168.30.10/24 dev eth0
sudo ip -n pc8 addr add 192.168.30.20/24 dev eth0
sudo ip -n pc9 addr add 192.168.30.30/24 dev eth0
```

🧪 **Check:**

```bash
sudo ip -n pc1 -4 addr show
```

👀 A line similar to:

```text
inet 192.168.10.10/24 scope global eth0
```

> [!WARNING]
> `ip a` alone shows the interfaces of your **real computer**. To see those of PC1, use `sudo ip -n pc1 -4 addr show`.

## 8. Test communication

### PC1 to PC2 and PC3

🧪 **Run:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
sudo ip netns exec pc1 ping -c 4 192.168.10.30
```

`ip netns exec pc1` runs the command inside PC1; `-c 4` sends four ICMP requests.

👀 **Possible result (times will vary):**

```text
64 bytes from 192.168.10.20: icmp_seq=1 ttl=64 time=...
4 packets transmitted, 4 received, 0% packet loss
```

🧠 The machines are in the same `192.168.10.0/24` network and on the same bridge `br1`. PC1 discovers its target's MAC address with ARP, sends it packets, and the target replies.

### PC1 to PC4

🧪 **Run:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.20.10
```

👀 **Expected failure:**

```text
ping: connect: Network is unreachable
```

🧠 PC4 is in another network (`192.168.20.0/24`), on another bridge (`br2`), and PC1 has no route to it.

✅ **Remember:** in our architecture, only machines on the same network can communicate. Routing will be covered in the next article.

---

# 💥 BREAK

## 9. Error 1: an address from another network

We give PC2 an address from network 2, while leaving it on `br1`.

🧪 **Run:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.20.20/24 dev eth0
sudo ip netns exec pc1 ping -c 4 192.168.20.20
```

👀 **Expected failure:**

```text
ping: connect: Network is unreachable
```

🧠 For PC1, this address belongs to another network, and no route leads there.

> [!NOTE]
> PC5 also uses `192.168.20.20`, but on `br2`, a segment isolated from `br1`: there is no conflict here.

🔧 **Fix:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

👀 Communication works again.

## 10. Error 2: different masks

PC1 keeps `192.168.10.10/24`. PC2 gets `192.168.10.200/25`.

The `/25` mask (`255.255.255.128`) splits the `/24` in two:

| Subnet | Full range | Usable addresses | Broadcast |
|---|---|---|---|
| `192.168.10.0/25` | `.0` to `.127` | `.1` to `.126` | `.127` |
| `192.168.10.128/25` | `.128` to `.255` | `.129` to `.254` | `.255` |

| Machine | Its network | What it thinks of the other |
|---|---|---|
| PC1 (`/24`) | `192.168.10.0/24` | "PC2 is local, I will look for its MAC with ARP." |
| PC2 (`/25`) | `192.168.10.128/25` | "PC1 is outside my network, and I have no route." |

🧪 **Change PC2:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.200/25 dev eth0
```

🧪 **Test PC1 to PC2:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.200
```

👀 The `ping` fails. Depending on the kernel configuration (notably `rp_filter`), you may see:

- `100% packet loss` with no other message: PC2 receives, but cannot reply;
- `Destination Host Unreachable`: PC1 got no ARP reply.

🧪 **Test PC2 to PC1:**

```bash
sudo ip netns exec pc2 ping -c 4 192.168.10.10
```

👀 `ping: connect: Network is unreachable`

🔧 **Fix:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

✅ **Remember:** two addresses that look alike can belong to different subnets. Each machine relies on **its own** mask.

---

# 🩺 TROUBLESHOOT

## 11. Calculate your computer's configuration

🧪 **Run:**

```bash
ip a
```

Find your main interface (`wlp2s0`, `enp0s31f6`, `eth0`...) and its `inet` line, for example:

```text
inet 192.168.1.20/24 brd 192.168.1.255 scope global wlp2s0
```

Using **only** the address and the prefix, calculate:

1. your subnet mask;
2. your network address;
3. your broadcast address.

<details>
<summary><b>Show the answer for the example 192.168.1.20/24</b></summary>

- Mask: `255.255.255.0`
- Network address: `192.168.1.0`
- Broadcast: `192.168.1.255`

</details>

Then compare with the value after `brd` (it is not always shown), and check your network:

```bash
ip route
```

```text
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.20
```

✅ **Remember:** calculate first, ask Linux afterwards.

---

## 12. 🧹 Clean up the lab

No need to reboot. Deleting a namespace also deletes its veth pair.

```bash
for i in 1 2 3 4 5 6 7 8 9; do sudo ip netns del pc$i; done
for i in 1 2 3; do sudo ip link del br$i; done
```

---

# 🏁 Conclusion

| Concept | What you discovered |
|---|---|
| **IPv4 address** | It identifies an interface at the IP level. |
| **Mask** | It determines a machine's local network. |
| **Network / broadcast** | The first address names the subnet, the last one targets its hosts (classic case, up to `/30`). |
| **MAC and ARP** | ARP finds the MAC address matching a local IPv4 address. |
| **Routing** | Without a route, another network stays unreachable. |

**Next article:** IP routing and gateways, so our three networks can communicate.

---

**HEAVYLOCK — Build locks. Learn how they break!**
