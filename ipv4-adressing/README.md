# HEAVYLOCK — Networking Lab 02: IPv4 Addressing and Subnetting

> [!NOTE]
> **Goal:** Understand IPv4 addressing and subnetting by building three independent networks on a Linux machine.
>
> **Environment:** Linux — Debian / Ubuntu

---

## 🎯 Lab Objectives

In this lab, you will build three independent IPv4 networks. Each network will contain three machines.

You will learn how to:

- Understand IPv4 addresses and subnet masks.
- Identify network addresses and broadcast addresses.
- Understand the role of MAC addresses.
- Test communication between machines on the same network.
- Identify why communication fails when IP addresses or subnet masks are incorrectly configured.

> [!IMPORTANT]
> **Do not let the number of commands intimidate you.**
>
> You only need to understand the configuration of one machine, PC1, to understand how to configure the others. The procedure is the same for every machine. You can also refer to the network diagram whenever you need to check how the machines are connected.

### Prerequisites

- Ubuntu 22.04 / 24.04 or Debian 12 / 13.
- A working terminal.
- `iproute2` and `iputils-ping` installed.

🧪 Install the required packages if necessary:

```bash
sudo apt update
sudo apt install iproute2 iputils-ping
```

---

## 🗺️ 1. Understanding the Network Topology

We will create three separate networks.

Each network will contain three machines using a `/24` subnet mask.

### Network 1

| Machine | IPv4 address | Network |
|---|---|---|
| PC1 | `192.168.10.10/24` | `192.168.10.0/24` |
| PC2 | `192.168.10.20/24` | `192.168.10.0/24` |
| PC3 | `192.168.10.30/24` | `192.168.10.0/24` |

All three machines will be connected to the bridge `br1`.

### Network 2

| Machine | IPv4 address | Network |
|---|---|---|
| PC4 | `192.168.20.10/24` | `192.168.20.0/24` |
| PC5 | `192.168.20.20/24` | `192.168.20.0/24` |
| PC6 | `192.168.20.30/24` | `192.168.20.0/24` |

All three machines will be connected to the bridge `br2`.

### Network 3

| Machine | IPv4 address | Network |
|---|---|---|
| PC7 | `192.168.30.10/24` | `192.168.30.0/24` |
| PC8 | `192.168.30.20/24` | `192.168.30.0/24` |
| PC9 | `192.168.30.30/24` | `192.168.30.0/24` |

All three machines will be connected to the bridge `br3`.

### Understanding the Linux components

- **Linux host:** Your physical Linux machine.
- **Network namespaces:** They allow us to create isolated network environments. Each namespace will represent one machine.
- **Virtual Ethernet (veth):** A pair of virtual interfaces that allows two network environments to communicate.
- **Linux bridge:** It connects several network interfaces at Layer 2, like a network switch.

> [!IMPORTANT]
> A bridge is not a router. It connects machines at Layer 2, but it does not automatically route traffic between different IP networks.

---

## 🧪 2. Creating the Bridges

First, create the three bridges.

🧪 Create them:

```bash
sudo ip link add br1 type bridge
sudo ip link add br2 type bridge
sudo ip link add br3 type bridge
```

🧪 Bring the bridges up:

```bash
sudo ip link set br1 up
sudo ip link set br2 up
sudo ip link set br3 up
```

👀 Verify that the bridges have been created:

```bash
ip -br link show type bridge
```

You should see `br1`, `br2`, and `br3` in the output.

---

## 🧪 3. Creating the Network Namespaces

Now create nine network namespaces, one for each machine.

🧪 Run:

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

👀 Verify:

```bash
ip netns list
```

You should see all nine namespaces.

---

## 🧪 4. Connecting the Machines to the Bridges

Each machine needs a virtual network interface connected to its network's bridge.

We will start with PC1.

### Understanding the configuration of PC1

🧪 Run these commands one by one:

```bash
sudo ip link add p1 type veth peer name eth0
sudo ip link set eth0 netns pc1
sudo ip link set p1 master br1
sudo ip link set p1 up
sudo ip netns exec pc1 ip link set lo up
sudo ip netns exec pc1 ip link set eth0 up
```

### What do these commands do?

| Command | Purpose |
|---|---|
| `ip link add p1 type veth peer name eth0` | Creates a pair of connected virtual Ethernet interfaces. |
| `ip link set eth0 netns pc1` | Moves `eth0` into the `pc1` namespace. |
| `ip link set p1 master br1` | Connects `p1` to bridge `br1`. |
| `ip link set p1 up` | Activates the host-side interface. |
| `ip netns exec pc1 ip link set lo up` | Activates the loopback interface inside PC1. |
| `ip netns exec pc1 ip link set eth0 up` | Activates PC1's network interface. |

🧠 **Understanding the connection:**

- `eth0` belongs to PC1.
- `p1` remains on the Linux host.
- `p1` is connected to bridge `br1`.
- The veth pair connects PC1 to the bridge.

The same procedure applies to all the other machines. Only the interface names, namespace names, and bridges change.

### Connecting the other machines

🧪 Run:

```bash
# PC2
sudo ip link add p2 type veth peer name eth0
sudo ip link set eth0 netns pc2
sudo ip link set p2 master br1
sudo ip link set p2 up
sudo ip netns exec pc2 ip link set lo up
sudo ip netns exec pc2 ip link set eth0 up

# PC3
sudo ip link add p3 type veth peer name eth0
sudo ip link set eth0 netns pc3
sudo ip link set p3 master br1
sudo ip link set p3 up
sudo ip netns exec pc3 ip link set lo up
sudo ip netns exec pc3 ip link set eth0 up

# PC4
sudo ip link add p4 type veth peer name eth0
sudo ip link set eth0 netns pc4
sudo ip link set p4 master br2
sudo ip link set p4 up
sudo ip netns exec pc4 ip link set lo up
sudo ip netns exec pc4 ip link set eth0 up

# PC5
sudo ip link add p5 type veth peer name eth0
sudo ip link set eth0 netns pc5
sudo ip link set p5 master br2
sudo ip link set p5 up
sudo ip netns exec pc5 ip link set lo up
sudo ip netns exec pc5 ip link set eth0 up

# PC6
sudo ip link add p6 type veth peer name eth0
sudo ip link set eth0 netns pc6
sudo ip link set p6 master br2
sudo ip link set p6 up
sudo ip netns exec pc6 ip link set lo up
sudo ip netns exec pc6 ip link set eth0 up

# PC7
sudo ip link add p7 type veth peer name eth0
sudo ip link set eth0 netns pc7
sudo ip link set p7 master br3
sudo ip link set p7 up
sudo ip netns exec pc7 ip link set lo up
sudo ip netns exec pc7 ip link set eth0 up

# PC8
sudo ip link add p8 type veth peer name eth0
sudo ip link set eth0 netns pc8
sudo ip link set p8 master br3
sudo ip link set p8 up
sudo ip netns exec pc8 ip link set lo up
sudo ip netns exec pc8 ip link set eth0 up

# PC9
sudo ip link add p9 type veth peer name eth0
sudo ip link set eth0 netns pc9
sudo ip link set p9 master br3
sudo ip link set p9 up
sudo ip netns exec pc9 ip link set lo up
sudo ip netns exec pc9 ip link set eth0 up
```

---

## 🧪 5. Assigning MAC Addresses

A network interface needs a MAC address to communicate at Layer 2.

Linux normally assigns MAC addresses automatically. In this lab, we will assign them explicitly to make sure that each machine has a unique address.

We will start with PC1.

🧪 Assign its MAC address:

```bash
sudo ip -n pc1 link set eth0 address 02:00:00:00:10:01
```

### Understanding the command

| Element | Meaning |
|---|---|
| `ip` | Network configuration tool. |
| `-n pc1` | Executes the operation inside namespace `pc1`. |
| `link set` | Modifies a network interface. |
| `eth0` | The interface being configured. |
| `address` | Specifies the MAC address. |

### Assigning MAC addresses to all machines

🧪 Run:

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

👀 Verify the MAC addresses of the first three machines:

```bash
sudo ip -n pc1 -br link
sudo ip -n pc2 -br link
sudo ip -n pc3 -br link
```

Look for the `eth0` interface and its MAC address.

---

## 🧪 6. Assigning IPv4 Addresses

Now we will assign an IPv4 address to each machine.

We will start with PC1.

🧪 Run:

```bash
sudo ip -n pc1 addr add 192.168.10.10/24 dev eth0
```

### Understanding the command

| Element | Meaning |
|---|---|
| `ip` | Network configuration tool. |
| `-n pc1` | Executes the operation inside namespace `pc1`. |
| `addr add` | Adds an IP address. |
| `192.168.10.10/24` | The IPv4 address and its prefix length. |
| `dev eth0` | Specifies the interface receiving the address. |

The `/24` prefix corresponds to the subnet mask:

```text
255.255.255.0
```

### Understanding the network

For the address `192.168.10.10/24`:

| Element | Value |
|---|---|
| IP address | `192.168.10.10` |
| Subnet mask | `255.255.255.0` |
| Prefix | `/24` |
| Network address | `192.168.10.0` |
| First usable address | `192.168.10.1` |
| Last usable address | `192.168.10.254` |
| Broadcast address | `192.168.10.255` |

### Assigning addresses to all machines

🧪 Run:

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

👀 Verify PC1's IPv4 configuration:

```bash
sudo ip -n pc1 -4 addr show
```

You should find an output similar to:

```text
inet 192.168.10.10/24 scope global eth0
```

> [!NOTE]
> Running `ip a` directly on your Linux host displays the host's network interfaces, not the interfaces inside your namespaces.
>
> To inspect a namespace, use `sudo ip -n <namespace> -4 addr show`.

---

## 🧪 7. Testing Communication Between Machines

Now that the machines have their MAC and IPv4 addresses, we can test communication.

### PC1 → PC2

PC1 and PC2 belong to the same network:

- PC1: `192.168.10.10/24`
- PC2: `192.168.10.20/24`
- Network: `192.168.10.0/24`

🧪 From PC1, ping PC2:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

👀 Expected result:

You should receive four replies, with `0% packet loss`.

🧠 **What happens?**

Both machines belong to the same IP network and are connected to the same bridge.

Before sending the Ethernet frame, PC1 needs to discover PC2's MAC address. It uses ARP to resolve the IPv4 address into a MAC address.

### PC1 → PC3

PC3 also belongs to the same network.

🧪 Run:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.30
```

👀 The communication should work.

### PC1 → PC4

Now try to communicate with PC4:

- PC1: `192.168.10.10/24`
- PC4: `192.168.20.10/24`

🧪 Run:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.20.10
```

👀 The communication should fail. You may see an error similar to:

```text
ping: connect: Network is unreachable
```

🧠 **Why does it fail?**

PC1 and PC4 belong to different IP networks.

They are also connected to different bridges. There is no router between these networks, so PC1 has no route to reach PC4.

> [!IMPORTANT]
> A bridge connects machines at Layer 2. To communicate between different IP networks, you need a router or another valid routing configuration.

---

## 💥 8. BREAK — Incorrect IP Address Configuration

Now we will intentionally introduce a configuration error.

The goal is to understand why two machines may fail to communicate even when they are physically connected to the same bridge.

### Scenario 1: PC2 has an IP address from another network

Initially:

- PC1: `192.168.10.10/24`
- PC2: `192.168.10.20/24`

Both machines belong to `192.168.10.0/24`.

We will change PC2's address to `192.168.20.20/24`.

🧪 First, remove its current IPv4 address:

```bash
sudo ip -n pc2 addr flush dev eth0
```

🧪 Assign the incorrect address:

```bash
sudo ip -n pc2 addr add 192.168.20.20/24 dev eth0
```

Now PC2 belongs to `192.168.20.0/24`, while PC1 still belongs to `192.168.10.0/24`.

🧪 From PC1, try to ping PC2:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.20.20
```

👀 The communication should fail.

🧠 **Why?**

PC1 considers `192.168.20.20` to be outside its local network. It needs a route to reach that destination, but no router is available.

### Restoring the correct configuration

🧪 Remove the incorrect address:

```bash
sudo ip -n pc2 addr flush dev eth0
```

🧪 Restore PC2's original address:

```bash
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
```

🧪 Test communication again:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

👀 Communication should work again.

---

## 💥 9. BREAK — Incorrect Subnet Mask Configuration

Now we will introduce a different type of error.

This time, PC1 and PC2 will have addresses that appear to belong to the same network, but their subnet masks will be different.

Initially:

- PC1: `192.168.10.10/24`
- PC2: `192.168.10.20/24`

We will change PC2's configuration to:

```text
192.168.10.200/25
```

### Understanding the problem

A `/25` prefix corresponds to this subnet mask:

```text
255.255.255.128
```

A `/25` divides a `/24` network into two smaller networks:

| Network | Address range | Broadcast |
|---|---|---|
| `192.168.10.0/25` | `192.168.10.0` – `192.168.10.127` | `192.168.10.127` |
| `192.168.10.128/25` | `192.168.10.128` – `192.168.10.255` | `192.168.10.255` |

The usable host ranges are:

- `192.168.10.1` – `192.168.10.126`
- `192.168.10.129` – `192.168.10.254`

PC1 uses `/24`, while PC2 will use `/25`.

This creates an inconsistency in how the two machines determine whether the other machine is on their local network.

### Changing PC2's subnet mask

🧪 Remove PC2's current address:

```bash
sudo ip -n pc2 addr flush dev eth0
```

🧪 Assign the new address and prefix:

```bash
sudo ip -n pc2 addr add 192.168.10.200/25 dev eth0
```

### Testing from PC1

🧪 Run:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.200
```

👀 The communication should fail. You may see an output similar to:

```text
From 192.168.10.10 icmp_seq=1 Destination Host Unreachable
```

🧠 **Why does it fail?**

PC1 uses `/24`. It considers PC2's address to be on its local network and tries to reach it directly using ARP.

However, PC2 uses `/25`. It considers PC1's address to be outside its own network.

The two machines therefore do not agree on how to reach each other.

### Testing from PC2

🧪 Now try the opposite direction:

```bash
sudo ip netns exec pc2 ping -c 4 192.168.10.10
```

👀 You may see an error similar to:

```text
ping: connect: Network is unreachable
```

### Restoring the correct configuration

🧪 Remove PC2's incorrect address:

```bash
sudo ip -n pc2 addr flush dev eth0
```

🧪 Restore its original configuration:

```bash
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
```

🧪 Test again from PC1:

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

👀 Communication should work again.

---

## 🔎 10. TROUBLESHOOT — Understanding Your Own IPv4 Configuration

Now let's look at the IPv4 configuration of your physical Linux machine.

🧪 Run:

```bash
ip a
```

Find the network interface currently connected to your network.

Depending on your system, its name could look like:

- `wlp2s0` for Wi-Fi.
- `enp0s31f6` for Ethernet.

You may see an output similar to:

```text
inet 192.168.1.20/24 brd 192.168.1.255 scope global wlp2s0
```

Let's interpret it.

| Element | Value |
|---|---|
| IPv4 address | `192.168.1.20` |
| Prefix | `/24` |
| Subnet mask | `255.255.255.0` |
| Network address | `192.168.1.0` |
| Broadcast address | `192.168.1.255` |

👁️ **Look at the IP address and prefix assigned to your interface.**

Try to calculate the network address and broadcast address yourself before checking the result.

🧪 You can also inspect your routing table:

```bash
ip route
```

You may see an entry similar to:

```text
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.20
```

This entry indicates that your machine considers `192.168.1.0/24` to be directly connected through `wlp2s0`.

> [!NOTE]
> Your interface name, IP address, and routing table may be different. That is normal.
>
> The goal is to understand how to calculate the network information from your own configuration, rather than expecting your output to match the example exactly.

---

## 🧹 11. Cleaning Up the Lab

The namespaces, bridges, and virtual Ethernet interfaces created in this lab are temporary.

They are not persistent configurations. They will disappear when the system reboots.

You can simply restart your Linux machine to remove the lab environment.

---

## 🎓 Conclusion

In this lab, you learned how to:

- Create isolated Linux network environments.
- Connect machines using virtual Ethernet interfaces and bridges.
- Assign MAC addresses and IPv4 addresses.
- Understand subnet masks and network boundaries.
- Identify network and broadcast addresses.
- Test communication between machines.
- Understand the role of ARP in local communication.
- Diagnose communication failures caused by incorrect IP addresses or subnet masks.

Most importantly, you saw that having a physical or virtual connection between two machines is not enough. Their IP configuration must also be consistent.

In the next lab, we will explore **routing and gateways** to understand how machines communicate across different IP networks.

---

> **HEAVYLOCK**
>
> Build locks. Learn how they break!
