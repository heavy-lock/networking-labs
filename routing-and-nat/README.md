# HEAVYLOCK — Networking Lab 03: IPv4 NAT and Network Troubleshooting

🇫🇷 [Lire la version française](https://github.com/heavy-lock/networking-labs/blob/main/ipv4-nat/README.fr.md)

**Level:** Beginner · **Estimated time:** 1.5 to 2 hours · **Environment:** Linux (Ubuntu 22.04 / 24.04, Debian 12 / 13)

---

## 🎯 Lab objective

In this lab, you will build an isolated virtual network on your Linux machine to understand how IPv4 NAT works.

You will learn how to:

- Understand why NAT is used in IPv4 networks.
- Build a Linux router using network namespaces.
- Configure virtual network interfaces and a Linux bridge.
- Enable IPv4 forwarding.
- Configure SNAT and MASQUERADE.
- Understand PAT (Port Address Translation).
- Configure DNAT to redirect incoming connections.
- Observe network packets with `tcpdump`.
- Inspect connection tracking with `conntrack`.
- Troubleshoot common routing and NAT problems.

The goal is not just to make NAT work. You will also learn how to observe and troubleshoot it.

---

## 🧠 1. Understanding NAT

NAT stands for **Network Address Translation**.

It allows a network device, usually a router, to modify IP address information in packets as they pass through it.

Imagine a computer with this private IP address:

```text
192.168.1.10
```

It wants to communicate with a server:

```text
203.0.113.10
```

The router can replace the computer's private source address with its own WAN address.

**Before NAT:**

```text
Source      : 192.168.1.10
Destination : 203.0.113.10
```

**After NAT:**

```text
Source      : 203.0.113.1
Destination : 203.0.113.10
```

The server sees the router's address instead of the client's private address.

The router keeps track of the connection so that it can forward the reply to the correct client.

🧠 **Understand the difference:**

- Routing determines where a packet should go.
- NAT modifies address information in a packet.

NAT and routing are related, but they are not the same thing.

---

## 🧪 2. Preparing the environment

We will use Linux network namespaces.

A network namespace provides an isolated network environment with its own interfaces, IP addresses, routes and network configuration.

We will create four namespaces:

| Namespace | Role |
|---|---|
| `r` | Linux router |
| `c1` | Client 1 |
| `c2` | Client 2 |
| `srv` | Remote server |

### Install the required tools

🧪 **Run in your main Linux terminal:**

```bash
sudo apt update
sudo apt install -y iproute2 iptables conntrack tcpdump python3 curl iputils-ping
```

👀 **What these tools do:**

| Tool | Purpose |
|---|---|
| `ip` | Configure network interfaces and namespaces |
| `iptables` | Configure NAT rules |
| `conntrack` | Inspect tracked network connections |
| `tcpdump` | Capture network packets |
| `python3` | Start a small HTTP server |
| `curl` | Test HTTP connections |
| `ping` | Test IP connectivity |

---

## 🗺️ 3. Understanding the network topology

We will build the following network:

```text
                  LAN
             192.168.1.0/24

        ┌───────────────┐
        │   Client 1    │
        │ 192.168.1.10  │
        └───────┬───────┘
                │
        ┌───────┴───────┐
        │   Client 2    │
        │ 192.168.1.20  │
        └───────┬───────┘
                │
        ┌───────┴────────┐
        │                │
        │    Router r    │
        │                │
        │  LAN: .1       │
        │  WAN: .1       │
        │                │
        └───────┬────────┘
                │
                │
                 WAN
           203.0.113.0/24
                │
        ┌───────┴───────┐
        │ Remote server │
        │ 203.0.113.10  │
        └───────────────┘
```

IP addressing:

| Device | Interface | IPv4 address |
|---|---|---|
| Router | LAN | `192.168.1.1/24` |
| Client 1 | `c1-eth0` | `192.168.1.10/24` |
| Client 2 | `c2-eth0` | `192.168.1.20/24` |
| Router | WAN | `203.0.113.1/24` |
| Server | `srv-eth0` | `203.0.113.10/24` |

**Note:** `203.0.113.0/24` is a reserved documentation network. It does not represent a real public Internet connection.

---

## 🧪 4. Creating the network namespaces

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns add r
sudo ip netns add c1
sudo ip netns add c2
sudo ip netns add srv
```

👀 **Check the namespaces:**

```bash
sudo ip netns list
```

Expected result:

```text
srv
c2
c1
r
```

🧠 **Understand:**

Each namespace has its own network stack.

This allows us to simulate multiple independent machines on one Linux computer.

---

## 🧪 5. Creating virtual network interfaces

We will use virtual Ethernet pairs, also called `veth` pairs.

A `veth` pair works like a virtual network cable: packets sent through one end arrive at the other end.

### Create the Client 1 connection

🧪 **Run in your main Linux terminal:**

```bash
sudo ip link add c1-eth0 type veth peer name r-c1
sudo ip link set c1-eth0 netns c1
sudo ip link set r-c1 netns r
```

### Create the Client 2 connection

```bash
sudo ip link add c2-eth0 type veth peer name r-c2
sudo ip link set c2-eth0 netns c2
sudo ip link set r-c2 netns r
```

### Create the router-to-server connection

```bash
sudo ip link add r-srv type veth peer name srv-eth0
sudo ip link set r-srv netns r
sudo ip link set srv-eth0 netns srv
```

🧠 **Understand:**

We now have three virtual connections:

- Client 1 ↔ Router
- Client 2 ↔ Router
- Router ↔ Server

The router will use these interfaces to connect the different networks.

---

## 🧪 6. Configuring the router's LAN

Both clients must belong to the same local network.

We will create a Linux bridge inside the router namespace.

A bridge connects multiple network interfaces at Layer 2, like an Ethernet switch.

### Create the bridge

🧪 **Run in your main Linux terminal:**

```bash
sudo ip -n r link add br-lan type bridge
```

### Attach the client interfaces to the bridge

```bash
sudo ip -n r link set r-c1 master br-lan
sudo ip -n r link set r-c2 master br-lan
```

### Assign the router's LAN address

```bash
sudo ip -n r addr add 192.168.1.1/24 dev br-lan
```

### Enable the interfaces

```bash
sudo ip -n r link set lo up
sudo ip -n r link set br-lan up
sudo ip -n r link set r-c1 up
sudo ip -n r link set r-c2 up
```

👀 **Check the configuration:**

```bash
sudo ip -n r -br addr
```

You should see entries similar to:

```text
br-lan    UP    192.168.1.1/24
r-c1      UP
r-c2      UP
```

🧠 **Understand:**

The address `192.168.1.1` belongs to the bridge and will act as the default gateway for the LAN.

Both clients are connected to the same LAN through this bridge.

---

## 🧪 7. Configuring the router's WAN interface

The router also needs an interface connected to the server network.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip -n r addr add 203.0.113.1/24 dev r-srv
sudo ip -n r link set r-srv up
```

👀 **Check the interfaces:**

```bash
sudo ip -n r -br addr
```

You should now see:

```text
br-lan    UP    192.168.1.1/24
r-srv     UP    203.0.113.1/24
```

🧠 **Understand:**

The router now has two network connections:

- `br-lan`: connected to the LAN.
- `r-srv`: connected to the WAN network.

It can receive packets from the LAN and forward them towards the WAN.

---

## 🧪 8. Configuring the clients

We will assign an IP address to each client.

### Client 1

🧪 **Run in your main Linux terminal:**

```bash
sudo ip -n c1 addr add 192.168.1.10/24 dev c1-eth0
sudo ip -n c1 link set lo up
sudo ip -n c1 link set c1-eth0 up
sudo ip -n c1 route add default via 192.168.1.1
```

### Client 2

```bash
sudo ip -n c2 addr add 192.168.1.20/24 dev c2-eth0
sudo ip -n c2 link set lo up
sudo ip -n c2 link set c2-eth0 up
sudo ip -n c2 route add default via 192.168.1.1
```

👀 **Check Client 1's routes:**

```bash
sudo ip -n c1 route
```

Expected result:

```text
default via 192.168.1.1 dev c1-eth0
192.168.1.0/24 dev c1-eth0 proto kernel scope link
```

🧠 **Understand:**

The default route tells the client to send packets destined for other networks to `192.168.1.1`.

That address belongs to our router.

---

## 🧪 9. Configuring the server

The server needs an IP address in the WAN network.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip -n srv addr add 203.0.113.10/24 dev srv-eth0
sudo ip -n srv link set lo up
sudo ip -n srv link set srv-eth0 up
```

👀 **Check the server interface:**

```bash
sudo ip -n srv -br addr
```

Expected result:

```text
srv-eth0    UP    203.0.113.10/24
```

🧠 **Important:**

We deliberately do not configure a default route on the server.

It can receive packets from the WAN network, but it does not know how to send replies to the private `192.168.1.0/24` network.

This will help us understand why NAT is useful.

---

## 🧪 10. Enabling IPv4 forwarding

Before configuring NAT, the router must be able to forward packets between its interfaces.

Linux does not automatically forward IPv4 packets between interfaces.

We must enable IPv4 forwarding.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r sysctl -w net.ipv4.ip_forward=1
```

👀 **Expected result:**

```text
net.ipv4.ip_forward = 1
```

Check the value:

```bash
sudo ip netns exec r sysctl net.ipv4.ip_forward
```

🧠 **Understand:**

- `0`: IPv4 forwarding is disabled.
- `1`: IPv4 forwarding is enabled.

The router can now forward IPv4 packets between the LAN and WAN.

**Important:** Enabling forwarding does not automatically configure NAT.

---

## 🧪 11. Testing the network before NAT

Let's check that the devices can communicate.

### Ping the router from Client 1

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec c1 ping -c 4 192.168.1.1
```

👀 **Expected result:**

```text
4 packets transmitted, 4 received
```

### Test communication between the clients

```bash
sudo ip netns exec c1 ping -c 4 192.168.1.20
```

This should work because both clients belong to the same LAN.

### Test the remote server

```bash
sudo ip netns exec c1 ping -c 4 203.0.113.10
```

The communication should fail or time out.

🧠 **Why?**

The packet can reach the server, but the server has no route back to `192.168.1.10`.

It does not know how to send its reply to the client.

We will solve this problem with NAT.

---

# 🔥 PART 2 — CONFIGURING NAT

## 🧪 12. Starting an HTTP server

We will start a small HTTP server inside the `srv` namespace.

It will allow us to test connections with `curl`.

🧪 **Open a second Linux terminal.**

Run:

```bash
sudo ip netns exec srv python3 -m http.server 80 --bind 203.0.113.10
```

👀 **Expected result:**

```text
Serving HTTP on 203.0.113.10 port 80
```

Keep this terminal open.

The HTTP server is now waiting for connections.

---

## 🧪 13. Configuring SNAT

SNAT means **Source Network Address Translation**.

It changes the source IP address of a packet.

In our lab, we will replace the client's private address with the router's WAN address.

### Add the SNAT rule

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o r-srv -j SNAT --to-source 203.0.113.1
```

🧠 **Understand the command:**

| Element | Meaning |
|---|---|
| `iptables` | Firewall and NAT rule management tool |
| `-t nat` | Selects the NAT table |
| `-A POSTROUTING` | Adds a rule to the POSTROUTING chain |
| `-s 192.168.1.0/24` | Matches packets from the LAN |
| `-o r-srv` | Matches packets leaving through the WAN interface |
| `-j SNAT` | Applies source address translation |
| `--to-source 203.0.113.1` | Sets the translated source address |

### Test the HTTP connection

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

👀 **Expected result:**

You should receive an HTTP response containing the server's directory listing.

Now look at the terminal running the HTTP server.

You should see a request coming from:

```text
203.0.113.1
```

🧠 **Understand:**

The server no longer sees the private address `192.168.1.10`.

It sees the router's WAN address: `203.0.113.1`.

The router uses connection tracking to forward the reply to the correct client.

That is how SNAT works.

---

## 🧪 14. Understanding MASQUERADE

MASQUERADE is another way to perform source address translation.

It is similar to SNAT, but automatically uses the address of the outgoing interface.

It is particularly useful when the interface address can change, for example with a dynamically assigned Internet connection.

### Remove the previous SNAT rule

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r iptables -t nat -F POSTROUTING
```

This command removes the rules from the POSTROUTING chain of the NAT table inside our router.

### Add a MASQUERADE rule

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o r-srv -j MASQUERADE
```

### Test again

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

The connection should work.

🧠 **SNAT or MASQUERADE?**

| SNAT | MASQUERADE |
|---|---|
| Source address is specified manually | Address is selected automatically |
| Suitable for static IP addresses | Suitable for dynamic IP addresses |
| Uses `--to-source` | Uses `-j MASQUERADE` |

**Remember:** Both translate the source address. The choice depends on the network configuration.

---

## 🧪 15. Understanding PAT

PAT means **Port Address Translation**.

It allows multiple connections to share the same translated IP address by using port numbers to distinguish them.

This is commonly used by home routers.

Imagine two clients:

```text
Client 1 : 192.168.1.10
Client 2 : 192.168.1.20
```

Both want to connect to the same server:

```text
203.0.113.10
```

The router can translate both private addresses to:

```text
203.0.113.1
```

However, it must keep separate connection mappings.

### Prepare the test

Make sure the MASQUERADE rule from the previous section is still active.

Open a new terminal for Client 1.

🧪 **Client 1 terminal:**

```bash
sudo ip netns exec c1 python3 -c 'import socket,time; s=socket.socket(); s.bind(("192.168.1.10",40000)); s.connect(("203.0.113.10",80)); print("Client 1 connected"); time.sleep(45)'
```

Open another terminal for Client 2.

🧪 **Client 2 terminal:**

```bash
sudo ip netns exec c2 python3 -c 'import socket,time; s=socket.socket(); s.bind(("192.168.1.20",40000)); s.connect(("203.0.113.10",80)); print("Client 2 connected"); time.sleep(45)'
```

Both clients attempt to use the same source port: `40000`.

### Inspect the connections

🧪 **Run in another Linux terminal:**

```bash
sudo ip netns exec r conntrack -L -p tcp
```

👀 **What should you look for?**

You should see information about the TCP connections between the clients and the server.

Both clients share the same translated WAN address, but the router must keep separate mappings for their connections.

Depending on the translation and available ports, a source port may be changed to avoid a collision.

🧠 **Understand:**

PAT allows multiple devices to share one translated IP address.

It uses connection information, including TCP or UDP ports, to distinguish communications.

---

## 🧪 16. Observing packets with tcpdump

Now we will observe what actually happens on the network.

`tcpdump` captures packets travelling through a network interface.

### Capture packets on the WAN interface

🧪 **Open another Linux terminal:**

```bash
sudo ip netns exec r tcpdump -ni r-srv
```

Leave the capture running.

In another terminal, send an HTTP request from Client 1:

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

👀 **What should you observe?**

On the router's WAN interface, you should see packets involving:

```text
203.0.113.1
```

and:

```text
203.0.113.10
```

The client's private source address has been replaced by the router's WAN address.

### Capture packets on the client

Open another terminal and run:

```bash
sudo ip netns exec c1 tcpdump -ni c1-eth0
```

Send another HTTP request.

🧠 **Compare the captures:**

On the client interface, you can observe packets using the client's private address.

On the router's WAN interface, you can observe packets after source address translation.

This is a practical way to see NAT in action.

To stop a capture, press:

```text
CTRL + C
```

---

# 🔥 PART 3 — DESTINATION NAT (DNAT)

## 🧪 17. Understanding DNAT

DNAT means **Destination Network Address Translation**.

Unlike SNAT, which changes the source address, DNAT changes the destination address.

It is commonly used to redirect incoming connections to a server inside a private network.

For example, a remote machine connects to:

```text
203.0.113.1:8080
```

The router redirects the connection to:

```text
192.168.1.10:80
```

The server inside the LAN receives the connection.

This is called **port forwarding**.

---

## 🧪 18. Starting an HTTP server inside the LAN

We will start another HTTP server, this time inside the `c1` namespace.

🧪 **Open a new Linux terminal:**

```bash
sudo ip netns exec c1 python3 -m http.server 80 --bind 192.168.1.10
```

👀 **Expected result:**

```text
Serving HTTP on 192.168.1.10 port 80
```

Keep this terminal open.

---

## 🧪 19. Configuring the DNAT rule

We will configure the router to redirect incoming TCP connections received on WAN port `8080` to the HTTP server at `192.168.1.10:80`.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r iptables -t nat -A PREROUTING -i r-srv -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80
```

🧠 **Understand the command:**

| Element | Meaning |
|---|---|
| `-t nat` | Selects the NAT table |
| `-A PREROUTING` | Adds a rule to the PREROUTING chain |
| `-i r-srv` | Matches packets arriving through the WAN interface |
| `-p tcp` | Matches TCP packets |
| `--dport 8080` | Matches destination port 8080 |
| `-j DNAT` | Applies destination address translation |
| `--to-destination 192.168.1.10:80` | Redirects traffic to the LAN server |

### Test the redirection

We will use the `srv` namespace as a remote machine.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec srv curl --max-time 5 http://203.0.113.1:8080/
```

👀 **Expected result:**

You should receive an HTTP response from the server running inside `c1`.

Look at the terminal running the `c1` HTTP server.

You should see the incoming request.

🧠 **Understand:**

The remote server contacted the router's WAN address.

The router changed the destination address and forwarded the connection to the server inside the LAN.

The reply returns through the router, which performs the reverse translation using connection tracking.

---

# 🔎 PART 4 — TROUBLESHOOTING

## 🧪 20. Checking NAT rules

We need to be able to inspect the rules configured on the router.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r iptables -t nat -L -n -v
```

👀 **What should you look for?**

You should see these chains:

```text
PREROUTING
INPUT
OUTPUT
POSTROUTING
```

The `POSTROUTING` chain contains our SNAT or MASQUERADE rule.

The `PREROUTING` chain contains our DNAT rule.

Packet and byte counters help you see whether rules are being used.

---

## 🧪 21. Inspecting connections with conntrack

`conntrack` allows us to inspect connections tracked by the Linux kernel.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r conntrack -L
```

👀 **What should you look for?**

You can find information about:

- The protocol.
- The source address.
- The destination address.
- Source and destination ports.
- NAT translation information.

🧠 **Understand:**

The router keeps connection information so that it can apply reverse translation to reply packets.

This tracking allows clients to receive replies after NAT has been applied.

---

## 🧪 22. Checking IPv4 forwarding

A common mistake is configuring a NAT rule without enabling IPv4 forwarding.

Let's check the current configuration.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r sysctl net.ipv4.ip_forward
```

Expected result:

```text
net.ipv4.ip_forward = 1
```

### Simulate a failure

Temporarily disable IPv4 forwarding:

```bash
sudo ip netns exec r sysctl -w net.ipv4.ip_forward=0
```

Now test the HTTP connection from Client 1:

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

The connection should fail.

### Fix the problem

```bash
sudo ip netns exec r sysctl -w net.ipv4.ip_forward=1
```

Run the HTTP test again.

The connection should work.

🧠 **Remember:**

A NAT rule alone is not enough.

The router must also be allowed to forward IPv4 packets between its interfaces.

---

## 🧪 23. Simulating an incorrect NAT rule

Imagine that we configured NAT on the wrong outgoing interface.

First, remove the POSTROUTING rules.

🧪 **Run in your main Linux terminal:**

```bash
sudo ip netns exec r iptables -t nat -F POSTROUTING
```

Now add an intentionally incorrect rule:

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o br-lan -j MASQUERADE
```

We used `br-lan` instead of `r-srv`.

Test the connection:

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

The connection should fail.

### Diagnose the problem

Inspect the NAT rules:

```bash
sudo ip netns exec r iptables -t nat -L POSTROUTING -n -v
```

Check the router interfaces:

```bash
sudo ip -n r -br addr
```

You should identify `r-srv` as the interface connected to the server network.

### Fix the rule

Remove the incorrect rule:

```bash
sudo ip netns exec r iptables -t nat -F POSTROUTING
```

Add the correct rule:

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o r-srv -j MASQUERADE
```

Test again:

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

The connection should now work.

🧠 **Remember:**

Using the wrong outgoing interface can prevent a NAT rule from matching packets.

Always check the interfaces and routes before changing rules randomly.

---

## 🧠 24. Understanding NAT chains

NAT rules are organized into different chains.

Here are the main chains used in this lab:

| Chain | Purpose |
|---|---|
| `PREROUTING` | Changes the destination before the routing decision |
| `POSTROUTING` | Changes the source before the packet leaves the router |
| `OUTPUT` | Handles packets generated locally by the router |

In this lab:

- DNAT is configured in `PREROUTING`.
- SNAT and MASQUERADE are configured in `POSTROUTING`.

**Important:** NAT table rules are mainly consulted when a new connection is created. Subsequent packets use the connection tracking information already established.

This is why changing a NAT rule does not necessarily change the behaviour of an existing connection immediately.

---

# 🔎 PART 5 — FINAL CHECKS AND CLEANUP

## 🧪 25. Checking the entire network

Before finishing, let's check the important parts of our lab.

### Check the namespaces

```bash
sudo ip netns list
```

### Check the router interfaces

```bash
sudo ip -n r -br addr
```

### Check Client 1 routes

```bash
sudo ip -n c1 route
```

### Check IPv4 forwarding

```bash
sudo ip netns exec r sysctl net.ipv4.ip_forward
```

### Check NAT rules

```bash
sudo ip netns exec r iptables -t nat -L -n -v
```

### Check tracked connections

```bash
sudo ip netns exec r conntrack -L
```

---

## 🧪 26. Cleaning up the lab

Before deleting the namespaces, stop the HTTP servers and any Python scripts that are still running.

Use `CTRL + C` in the terminals where they are running.

Then return to your main Linux terminal.

🧪 **Delete the namespaces:**

```bash
sudo ip netns del c1
sudo ip netns del c2
sudo ip netns del srv
sudo ip netns del r
```

👀 **Verify the cleanup:**

```bash
sudo ip netns list
```

If the list is empty, the lab has been removed.

🧠 **Understand:**

Deleting the namespaces also removes their virtual network interfaces and the bridge created inside the router namespace.

Your physical network interfaces have not been modified.

---

## 🎯 27. What you should have learned

At the end of this lab, you should be able to explain:

- Why NAT is used in IPv4 networks.
- The difference between routing and NAT.
- Why a router needs `net.ipv4.ip_forward`.
- How SNAT works.
- The difference between SNAT and MASQUERADE.
- How PAT works.
- How DNAT works.
- The purpose of `PREROUTING` and `POSTROUTING`.
- How to observe packets with `tcpdump`.
- How to inspect connections with `conntrack`.
- How to troubleshoot routing and NAT problems.

---

## 🔎 28. Going further

Try these exercises without immediately looking for the solution.

**Exercise 1 — Add another client**

Add a third client to the LAN.

Configure its IP address and check that it can access the remote server through NAT.

**Exercise 2 — Incorrect default gateway**

Change Client 1's default gateway.

Observe the result using `ping`, `curl` and `ip route`.

**Exercise 3 — Disable NAT**

Remove the MASQUERADE rule.

Observe what happens when the client tries to reach the server.

**Exercise 4 — Incorrect DNAT destination**

Change the destination IP address in the DNAT rule.

Observe the symptoms and identify the problem.

**Exercise 5 — Packet analysis**

Use `tcpdump` on different interfaces to compare packets before and after NAT translation.

---

**HEAVYLOCK — Build locks. Learn how they break!**
