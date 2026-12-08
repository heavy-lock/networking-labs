# HEAVYLOCK — Networking Lab 02: IPv4 Addressing and Subnetting

🇫🇷 [Lire la version française](README.fr.md)

> [!NOTE]
> **Level:** Beginner · **Estimated time:** 1.5 to 2 hours · **Environment:** Linux (Ubuntu 22.04 / 24.04, Debian 12 / 13)

---

## 🎯 Lab objective

In this lab, you will build three independent IPv4 networks, each containing three machines.

You will put into practice the concepts covered in the article:

- IPv4 addresses.
- Subnet masks.
- Network and broadcast addresses.
- MAC addresses.
- Communication between machines on the same network.
- Problems caused by incorrect IP addressing or subnet masks.

You will also deliberately introduce errors to understand why some communications work while others fail.

> [!IMPORTANT]
> **Don't let the number of commands intimidate you!**
>
> We are going to create nine machines, but you do not need to learn nine different procedures.
>
> **You only need to understand how to configure PC1.**
>
> The configuration of PC2, PC3, and the other machines follows exactly the same principle. Only the machine names, interfaces, bridges, and IP addresses change.
>
> You can always refer to the diagram to identify which network each machine belongs to and which address it should use.
>
> The goal is not to memorize every command, but to understand what each command does.

---

## ⭐ The essentials of this lab

If you only remember a few things, remember these:

1. An IPv4 address identifies a machine at the IP layer.
2. The subnet mask determines which network an address belongs to.
3. The network address identifies a subnet.
4. MAC addresses are necessary for Ethernet communication.
5. Incorrect IP addressing or subnet masks can prevent communication.

---

## 🧭 Lab overview

| Part | Topic | What you do |
|---|---|---|
| **Level 1** | Building the network | Create three bridges and nine network namespaces. |
| **Level 2** | IPv4 configuration | Assign MAC and IPv4 addresses to the machines. |
| **Level 3** | Testing communication | Test communication between machines on the same and different networks. |
| **BREAK** | Network failures | Deliberately introduce IP addressing and subnet mask errors. |
| **TROUBLESHOOT** | Your own network | Calculate your computer's network configuration. |

---

## 🧰 Before you start

**What you need:**

- Ubuntu 22.04 / 24.04
- Debian 12 / 13
- A terminal with `sudo` access.

**Required tools:**

- `iproute2`: manages network interfaces, bridges, and namespaces.
- `iputils-ping`: tests network connectivity.

**Installation if a tool is missing:**

```bash
sudo apt update
sudo apt install iproute2 iputils-ping
```

A full virtual machine is not required. We will use Linux *network namespaces* to simulate our nine machines.

---

## 📖 Legend

| Symbol | Meaning |
|---|---|
| 🎯 | Lab objective |
| 🧪 | Command to run |
| 👀 | Expected or possible result |
| 👁️ | What to look at |
| 🧠 | How to understand the result |
| ✅ | Key idea to remember |
| 🔎 | Going further |

---

# 🧱 Level 1 — Building the network

## 1️⃣ Understanding the network diagram

Before running any commands, take a moment to look at the diagram of our lab.

We are going to create three independent networks.

### Network 1 — 192.168.10.0/24

| Machine | IPv4 address |
|---|---|
| PC1 | 192.168.10.10/24 |
| PC2 | 192.168.10.20/24 |
| PC3 | 192.168.10.30/24 |

**Bridge:** `br1`

### Network 2 — 192.168.20.0/24

| Machine | IPv4 address |
|---|---|
| PC4 | 192.168.20.10/24 |
| PC5 | 192.168.20.20/24 |
| PC6 | 192.168.20.30/24 |

**Bridge:** `br2`

### Network 3 — 192.168.30.0/24

| Machine | IPv4 address |
|---|---|
| PC7 | 192.168.30.10/24 |
| PC8 | 192.168.30.20/24 |
| PC9 | 192.168.30.30/24 |

**Bridge:** `br3`

### Understanding the diagram elements

**Linux Host**

This is your actual Linux computer. It hosts the nine machines and the three bridges.

**Network namespaces**

A namespace is an isolated network environment. It has its own interfaces, IP addresses, and routing tables.

In our lab, each namespace represents a machine.

**Bridges**

A Linux bridge works like a virtual Ethernet switch.

It connects multiple interfaces within the same Ethernet segment.

- `br1` connects PC1, PC2, and PC3.
- `br2` connects PC4, PC5, and PC6.
- `br3` connects PC7, PC8, and PC9.

**veth interfaces**

A veth pair represents a virtual Ethernet cable with two endpoints.

For example, for PC1:

- `p1` stays on the Linux Host.
- `eth0` is moved into PC1.
- `p1` is connected to bridge `br1`.

The two interfaces are connected to each other like the two ends of a cable.

### Bridge and router: two different roles

A bridge connects machines within the same Ethernet segment.

A router allows different IP networks to communicate with each other.

In this lab, we will create three independent bridges, but no router.

This is intentional: we first want to understand how machines belonging to the same network communicate.

---

## 2️⃣ Create the bridges

We will create three bridges: `br1`, `br2`, and `br3`.

🧪 **Run:**

```bash
sudo ip link add br1 type bridge
sudo ip link add br2 type bridge
sudo ip link add br3 type bridge

sudo ip link set br1 up
sudo ip link set br2 up
sudo ip link set br3 up
```

### Understanding the commands

- `ip link add` creates a network interface.
- `type bridge` specifies that the new interface is a bridge.
- `ip link set` allows you to change an interface's state.
- `up` enables the interface.

We have now created three virtual Ethernet switches and enabled them.

🔎 **Verification:**

```bash
ip -br link show type bridge
```

👀 **Expected result:**

You should see the three bridges with the state `UP`.

---

## 3️⃣ Create the nine machines

Each machine will be represented by a namespace.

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

The `ip netns add` command creates a namespace.

We now have nine isolated network environments.

🔎 **Verification:**

```bash
ip netns list
```

👀 **Expected result:**

You should see all nine machines.

---

## 4️⃣ Connect the machines to the bridges

We will now connect each machine to its bridge.

### Understanding the PC1 configuration

Look at the diagram: PC1 belongs to Network 1 and must be connected to bridge `br1`.

We will create a veth pair, move one endpoint into PC1, and connect the other endpoint to the bridge.

🧪 **Run for PC1:**

```bash
sudo ip link add p1 type veth peer name eth0
sudo ip link set eth0 netns pc1
sudo ip link set p1 master br1
sudo ip link set p1 up
sudo ip netns exec pc1 ip link set lo up
sudo ip netns exec pc1 ip link set eth0 up
```

### Understanding each command

**1. Create the virtual cable**

```bash
sudo ip link add p1 type veth peer name eth0
```

This command creates two interfaces connected to each other: `p1` and `eth0`.

**2. Move eth0 into PC1**

```bash
sudo ip link set eth0 netns pc1
```

The `eth0` interface now belongs to the PC1 namespace.

**3. Connect p1 to bridge br1**

```bash
sudo ip link set p1 master br1
```

We connect the other end of the cable to the Network 1 bridge.

**4. Enable the interfaces**

```bash
sudo ip link set p1 up
sudo ip netns exec pc1 ip link set lo up
sudo ip netns exec pc1 ip link set eth0 up
```

These commands enable the interface on the Host side, PC1's loopback interface, and its `eth0` network interface.

PC1 is now connected to bridge `br1`.

### Apply the same procedure to the other machines

You have just understood how to configure PC1.

For the other eight machines, simply repeat exactly the same principle by following the diagram:

- PC2 and PC3 connect to `br1`.
- PC4, PC5, and PC6 connect to `br2`.
- PC7, PC8, and PC9 connect to `br3`.

🧪 **Run for the other eight machines:**

```bash
# PC2 -> br1
sudo ip link add p2 type veth peer name eth0
sudo ip link set eth0 netns pc2
sudo ip link set p2 master br1
sudo ip link set p2 up
sudo ip netns exec pc2 ip link set lo up
sudo ip netns exec pc2 ip link set eth0 up

# PC3 -> br1
sudo ip link add p3 type veth peer name eth0
sudo ip link set eth0 netns pc3
sudo ip link set p3 master br1
sudo ip link set p3 up
sudo ip netns exec pc3 ip link set lo up
sudo ip netns exec pc3 ip link set eth0 up

# PC4 -> br2
sudo ip link add p4 type veth peer name eth0
sudo ip link set eth0 netns pc4
sudo ip link set p4 master br2
sudo ip link set p4 up
sudo ip netns exec pc4 ip link set lo up
sudo ip netns exec pc4 ip link set eth0 up

# PC5 -> br2
sudo ip link add p5 type veth peer name eth0
sudo ip link set eth0 netns pc5
sudo ip link set p5 master br2
sudo ip link set p5 up
sudo ip netns exec pc5 ip link set lo up
sudo ip netns exec pc5 ip link set eth0 up

# PC6 -> br2
sudo ip link add p6 type veth peer name eth0
sudo ip link set eth0 netns pc6
sudo ip link set p6 master br2
sudo ip link set p6 up
sudo ip netns exec pc6 ip link set lo up
sudo ip netns exec pc6 ip link set eth0 up

# PC7 -> br3
sudo ip link add p7 type veth peer name eth0
sudo ip link set eth0 netns pc7
sudo ip link set p7 master br3
sudo ip link set p7 up
sudo ip netns exec pc7 ip link set lo up
sudo ip netns exec pc7 ip link set eth0 up

# PC8 -> br3
sudo ip link add p8 type veth peer name eth0
sudo ip link set eth0 netns pc8
sudo ip link set p8 master br3
sudo ip link set p8 up
sudo ip netns exec pc8 ip link set lo up
sudo ip netns exec pc8 ip link set eth0 up

# PC9 -> br3
sudo ip link add p9 type veth peer name eth0
sudo ip link set eth0 netns pc9
sudo ip link set p9 master br3
sudo ip link set p9 up
sudo ip netns exec pc9 ip link set lo up
sudo ip netns exec pc9 ip link set eth0 up
```

> [!IMPORTANT]
> **Do not try to memorize every line.** You can refer back to the PC1 configuration to understand the others. The diagram helps you identify which machines connect to which bridges.

---

# 🧱 Level 2 — Configuring MAC and IPv4 addresses

## 5️⃣ Assign MAC addresses

Before configuring IPv4 addresses, we will take care of the MAC addresses.

A MAC address identifies a network interface at the Ethernet layer.

When a machine wants to communicate with another machine on its local network, it needs to know that machine's MAC address. IPv4 uses ARP to discover this information.

In our lab, we explicitly assign a unique MAC address to each machine.

**Why?**

Because each interface needs a distinct MAC identity on its Ethernet network. Duplicate addresses can cause conflicts and prevent communication.

### Understanding PC1

For PC1, we will use:

`02:00:00:00:10:01`

The following command assigns this MAC address to its `eth0` interface.

🧪 **Run:**

```bash
sudo ip -n pc1 link set eth0 address 02:00:00:00:10:01
```

Explanation:

- `-n pc1` tells Linux that we are working inside the PC1 namespace.
- `link set` modifies the interface properties.
- `eth0` identifies the interface concerned.
- `address` allows us to define its MAC address.

### Apply the same logic to the other machines

Following the diagram, each machine receives a unique MAC address.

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

🔎 **Verification:**

```bash
sudo ip -n pc1 -br link
sudo ip -n pc2 -br link
sudo ip -n pc3 -br link
```

👁️ **Look at the MAC addresses:** they should all be different.

> [!NOTE]
> **Remember:** Linux normally assigns MAC addresses automatically. Here, we define them explicitly to ensure that each machine has a distinct address in our lab.

---

## 6️⃣ Assign IPv4 addresses

We now move on to IPv4 configuration.

### Understanding the PC1 configuration

According to the diagram, PC1 must use:

`192.168.10.10/24`

🧪 **Run:**

```bash
sudo ip -n pc1 addr add 192.168.10.10/24 dev eth0
```

Let's understand this command:

- `-n pc1`: the operation concerns PC1.
- `addr add`: adds an IP address.
- `192.168.10.10/24`: IPv4 address with its prefix.
- `dev eth0`: identifies the network interface concerned.

The `/24` prefix means that the first 24 bits represent the network portion.

It corresponds to the subnet mask:

`255.255.255.0`

For PC1, this gives us:

| Information | Value |
|---|---|
| IP address | `192.168.10.10` |
| Subnet mask | `255.255.255.0` |
| Prefix | `/24` |
| Network address | `192.168.10.0` |
| First usable address | `192.168.10.1` |
| Last usable address | `192.168.10.254` |
| Broadcast address | `192.168.10.255` |

You now understand how to configure a machine's IPv4 address.

### Configure the other eight machines

The procedure is exactly the same.

You simply need to use the addresses shown in the diagram.

🧪 **Run:**

```bash
# Network 1
sudo ip -n pc1 addr add 192.168.10.10/24 dev eth0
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

### Verify PC1's configuration

🧪 **Run:**

```bash
sudo ip -n pc1 -4 addr show
```

👀 **Expected result:**

You should see a line similar to:

```text
inet 192.168.10.10/24 scope global eth0
```

You can replace `pc1` with another machine's name to check its configuration.

> [!WARNING]
> **Be careful:** if you simply run `ip a`, you will display the interfaces of your actual Linux computer, not those inside the namespaces.
>
> To display PC1's configuration, you must use `sudo ip -n pc1 -4 addr show`.

---

# 🔬 Level 3 — Testing network communication

## 7️⃣ Test communication between machines

All machines now have a unique MAC address and an IPv4 address.

We will check whether they can communicate.

### PC1 communicates with PC2

🧪 **Run:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

Explanation:

- `ip netns exec pc1` runs a command inside PC1.
- `ping` tests connectivity using ICMP.
- `-c 4` requests four packets.
- `192.168.10.20` is PC2's IP address.

👀 **Expected result:**

You should receive responses similar to:

```text
64 bytes from 192.168.10.20: icmp_seq=1 ttl=64 time=...
64 bytes from 192.168.10.20: icmp_seq=2 ttl=64 time=...
64 bytes from 192.168.10.20: icmp_seq=3 ttl=64 time=...
64 bytes from 192.168.10.20: icmp_seq=4 ttl=64 time=...

4 packets transmitted, 4 received, 0% packet loss
```

The displayed times may vary.

### Why does it work?

PC1 has `192.168.10.10/24`.

PC2 has `192.168.10.20/24`.

Both machines belong to the `192.168.10.0/24` network.

They are also connected to the same bridge, `br1`.

PC1 can therefore use ARP to discover PC2's MAC address and then send its packets to it.

PC2 can receive the packets and reply.

> [!IMPORTANT]
> **Communication works because both machines belong to the same IP network and are connected to the same Ethernet segment.**

### PC1 communicates with PC3

🧪 **Run:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.30
```

Communication should also work for the same reasons.

### PC1 tries to reach PC4

🧪 **Run:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.20.10
```

This time, communication should fail.

👀 **Possible result:**

```text
ping: connect: Network is unreachable
```

### Why doesn't it work?

PC1 belongs to the network:

`192.168.10.0/24`

PC4 belongs to the network:

`192.168.20.0/24`

They belong to two different IP networks.

In addition, they are connected to two independent bridges:

- PC1 is connected to `br1`.
- PC4 is connected to `br2`.

No router has been configured between these networks.

> [!IMPORTANT]
> **Conclusion: in our architecture, only machines on the same network can communicate.**

To allow PC1 to communicate with PC4, we would need to configure routing.

We will study this feature in our next article about IP routing and gateways.

---

# 💥 BREAK — Deliberately introducing errors

Now that communication works, we will deliberately modify some configurations.

The goal is to understand the consequences of an incorrect IP address or subnet mask.

## 8️⃣ First error: an IP address belonging to another network

PC1 has:

`192.168.10.10/24`

PC2 normally has:

`192.168.10.20/24`

We will assign PC2 an address from Network 2.

🧪 **Run:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.20.20/24 dev eth0
```

The first command removes the IP addresses from PC2's `eth0` interface.

The second command assigns it a new address.

PC2 now has:

`192.168.20.20/24`

### Test communication

🧪 **Run from PC1:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.20.20
```

Communication should fail.

👀 **Possible result:**

```text
ping: connect: Network is unreachable
```

### Why?

PC1 belongs to `192.168.10.0/24`.

PC2 now has an address belonging to `192.168.20.0/24`.

PC1 therefore considers PC2 to be on another network.

Since no route to that network exists, it cannot reach it.

### Fix the error

🧪 **Run:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
```

PC2 now has its original address again.

Test once more:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

Communication should work.

---

## 9️⃣ Second error: different subnet masks

This time, we will keep addresses from the same range but change PC2's subnet mask.

PC1 has:

`192.168.10.10/24`

We will assign PC2:

`192.168.10.200/25`

Before testing, let's understand what changes.

### Understanding the /25 mask

The `/25` prefix corresponds to:

`255.255.255.128`

It divides the `192.168.10.0/24` network into two subnets:

| Subnet | Full range | Broadcast |
|---|---|---|
| `192.168.10.0/25` | `.0` to `.127` | `.127` |
| `192.168.10.128/25` | `.128` to `.255` | `.255` |

The usable addresses are:

- First subnet: `.1` to `.126`.
- Second subnet: `.129` to `.254`.

### What PC1 thinks

PC1 uses `/24`.

Its network is:

`192.168.10.0/24`

For PC1, addresses from `.0` to `.255` belong to its network.

When it wants to reach `192.168.10.200`, it therefore considers PC2 to be on its local network.

It will directly look for PC2's MAC address using ARP.

### What PC2 thinks

PC2 uses `/25`.

Its network is:

`192.168.10.128/25`

For PC2, addresses in its network start at `.128`.

However, PC1 has:

`192.168.10.10`

This address is outside PC2's network.

PC2 therefore considers PC1 to belong to another network.

Since no route to that network exists, PC2 cannot reply correctly.

> [!IMPORTANT]
> **We now have two machines that disagree about which network they belong to.**

### Change PC2's subnet mask

🧪 **Run:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.200/25 dev eth0
```

### Test from PC1 to PC2

🧪 **Run:**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.200
```

Communication should fail.

PC1 considers PC2 to be a local machine and sends its packets directly to it.

However, PC2 considers PC1's address to belong to another network. It has no route to reply.

👀 **Possible result:**

```text
From 192.168.10.10 icmp_seq=1 Destination Host Unreachable
```

The exact result may vary depending on the system's behavior.

### Test from PC2 to PC1

🧪 **Run:**

```bash
sudo ip netns exec pc2 ping -c 4 192.168.10.10
```

This time, you may get:

```text
ping: connect: Network is unreachable
```

Why?

PC2 uses `/25` and knows its network:

`192.168.10.128/25`

PC1's address is `192.168.10.10`, which is outside this network.

PC2 has no route that would allow it to reach PC1.

### Fix the subnet mask

We will put PC2 back into the same subnet as PC1.

🧪 **Run:**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
```

Test one last time:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

Communication should work.

### What you should remember

Two machines can have IP addresses that look similar but belong to different subnets because of their subnet masks.

The subnet mask determines how each machine identifies its local network.

IP configurations must therefore be consistent to allow proper communication.

---

# 🔎 TROUBLESHOOT — Calculate your own network configuration

## 🔟 Calculate your computer's network address

So far, we have used IP addresses chosen specifically for our lab.

Now, we will examine the network configuration of your actual Linux computer.

🧪 **Run:**

```bash
ip a
```

Find your main network interface, for example `wlp2s0` for Wi-Fi or `enp0s31f6` for Ethernet.

You should see a line similar to:

```text
inet 192.168.1.20/24 brd 192.168.1.255 scope global wlp2s0
```

The values will be different depending on your configuration.

### Exercise: calculate before checking

Do not immediately look at the other information displayed by Linux.

Using your IPv4 address and its prefix, try to determine:

1. Your subnet mask.
2. Your network address.
3. Your broadcast address.

For example, if your address is:

`192.168.1.20/24`

You should find:

- Subnet mask: `255.255.255.0`
- Network address: `192.168.1.0`
- Broadcast address: `192.168.1.255`

Take your time and perform the calculations yourself.

### Verify your results

After completing your calculations, return to the information displayed by:

```bash
ip a
```

You can compare:

- Your IP address and its prefix.
- Your broadcast address, displayed after `brd`.
- Your subnet mask, which you can derive from the prefix.

To verify your network address, run:

```bash
ip route
```

You should see a line similar to:

```text
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.20
```

Here, `192.168.1.0/24` indicates the network directly connected to your interface.

The values and interface name may vary.

> [!IMPORTANT]
> **The goal is to know how to calculate this information before asking Linux to display it for you.**

---

## 🧹 11. Clean up the lab

When you are finished, you can simply restart your Linux computer.

The namespaces, bridges, and veth interfaces created during this lab are temporary. They will disappear after a reboot unless you have configured them separately to persist.

---

# 🏁 Lab conclusion

In this lab, you built three independent IPv4 networks containing nine machines.

You learned that:

- An IPv4 address identifies a machine at the IP layer.
- The subnet mask determines which network an address belongs to.
- The network address identifies a subnet.
- The broadcast address allows communication with hosts on the subnet.
- MAC addresses are necessary for Ethernet communication.
- ARP discovers the MAC address corresponding to an IPv4 address on the local network.
- Inconsistent IP configurations can prevent communication.
- A router is necessary to connect different networks when no other route is available.

You also learned how to deliberately introduce errors and understand their causes.

In our next article, we will study IP routing and gateways to allow our three networks to communicate with each other.

---

**HEAVYLOCK — Build locks. Learn how they break!**
