# HEAVYLOCK — Networking Lab 02: IPv4 Addressing and Subnetting

🇬🇧 [Read the English version](README.md)

> [!NOTE]
> **Niveau :** Débutant · **Durée estimée :** 1 h 30 à 2 h · **Environnement :** Linux (Ubuntu 22.04 / 24.04, Debian 12 / 13)

---

## 🎯 Objectif du laboratoire

Dans ce laboratoire, tu vas construire trois réseaux IPv4 indépendants contenant chacun trois machines.

Tu vas mettre en pratique les notions étudiées dans l'article :

- Les adresses IPv4.
- Les masques de sous-réseau.
- Les adresses réseau et de broadcast.
- Les adresses MAC.
- La communication entre machines d'un même réseau.
- Les problèmes causés par une mauvaise configuration IP ou un mauvais masque.

Tu vas également provoquer volontairement des erreurs pour comprendre pourquoi certaines communications fonctionnent et pourquoi d'autres échouent.

> [!IMPORTANT]
> **Ne te laisse pas intimider par le nombre de commandes !**
>
> Nous allons créer neuf machines, mais tu n'as pas besoin d'apprendre neuf procédures différentes.
>
> **Il suffit de comprendre comment configurer PC1.**
>
> La configuration de PC2, PC3 et des autres machines suit exactement le même principe. Seuls les noms des machines, les interfaces, les bridges et les adresses IP changent.
>
> Tu pourras toujours te référer au schéma pour savoir quelle machine appartient à quel réseau et quelle adresse elle doit utiliser.
>
> L'objectif n'est pas de mémoriser toutes les commandes, mais de comprendre ce qu'elles font.

---

## ⭐ Les notions essentielles

Si tu ne devais retenir que quelques idées :

1. Une adresse IPv4 identifie une machine au niveau IP.
2. Le masque détermine le réseau auquel appartient une adresse.
3. L'adresse réseau identifie un sous-réseau.
4. Les adresses MAC sont nécessaires aux communications Ethernet.
5. Une mauvaise configuration IP ou un mauvais masque peuvent empêcher une communication.

---

## 🧭 Présentation du laboratoire

| Partie | Sujet | Ce que tu vas faire |
|---|---|---|
| **Niveau 1** | Construction du réseau | Créer trois bridges et neuf namespaces réseau. |
| **Niveau 2** | Configuration IPv4 | Attribuer des adresses MAC et IPv4 aux machines. |
| **Niveau 3** | Tests de communication | Tester les communications entre machines du même réseau et de réseaux différents. |
| **BREAK** | Pannes réseau | Introduire volontairement des erreurs d'adressage IP et de masque. |
| **TROUBLESHOOT** | Ton propre réseau | Calculer la configuration réseau de ton ordinateur. |

---

## 🧰 Avant de commencer

**Ce dont tu as besoin :**

- Ubuntu 22.04 / 24.04
- Debian 12 / 13
- Un terminal avec les droits `sudo`.

**Outils nécessaires :**

- `iproute2` : gestion des interfaces réseau, bridges et namespaces.
- `iputils-ping` : test de connectivité.

**Installation si un outil est manquant :**

```bash
sudo apt update
sudo apt install iproute2 iputils-ping
```

Aucune machine virtuelle complète n'est nécessaire. Nous allons utiliser les *network namespaces* de Linux pour simuler nos neuf machines.

---

## 📖 Légende

| Symbole | Signification |
|---|---|
| 🎯 | Objectif du laboratoire |
| 🧪 | Commande à exécuter |
| 👀 | Résultat attendu ou possible |
| 👁️ | Élément à observer |
| 🧠 | Comprendre le résultat |
| ✅ | Idée essentielle à retenir |
| 🔎 | Pour aller plus loin |

---

# 🧱 Niveau 1 — Construction du réseau

## 1️⃣ Comprendre le schéma réseau

Avant de taper les commandes, prends le temps de consulter le schéma de notre laboratoire.

Nous allons créer trois réseaux indépendants.

### Réseau 1 — 192.168.10.0/24

| Machine | Adresse IPv4 |
|---|---|
| PC1 | 192.168.10.10/24 |
| PC2 | 192.168.10.20/24 |
| PC3 | 192.168.10.30/24 |

**Bridge :** `br1`

### Réseau 2 — 192.168.20.0/24

| Machine | Adresse IPv4 |
|---|---|
| PC4 | 192.168.20.10/24 |
| PC5 | 192.168.20.20/24 |
| PC6 | 192.168.20.30/24 |

**Bridge :** `br2`

### Réseau 3 — 192.168.30.0/24

| Machine | Adresse IPv4 |
|---|---|
| PC7 | 192.168.30.10/24 |
| PC8 | 192.168.30.20/24 |
| PC9 | 192.168.30.30/24 |

**Bridge :** `br3`

### Comprendre les éléments du schéma

**Linux Host**

C'est ton véritable ordinateur Linux. Il héberge les neuf machines et les trois bridges.

**Network namespaces**

Un namespace est un environnement réseau isolé. Il possède ses propres interfaces, adresses IP et tables de routage.

Dans notre laboratoire, chaque namespace représente une machine.

**Bridges**

Un bridge Linux fonctionne comme un commutateur Ethernet virtuel.

Il connecte plusieurs interfaces dans un même segment Ethernet.

- `br1` connecte PC1, PC2 et PC3.
- `br2` connecte PC4, PC5 et PC6.
- `br3` connecte PC7, PC8 et PC9.

**Interfaces veth**

Une paire veth représente un câble Ethernet virtuel avec deux extrémités.

Par exemple, pour PC1 :

- `p1` reste sur le Linux Host.
- `eth0` est déplacée dans PC1.
- `p1` est connectée au bridge `br1`.

Les deux interfaces sont reliées entre elles comme les deux extrémités d'un câble.

### Bridge et routeur : deux rôles différents

Un bridge connecte des machines dans un même segment Ethernet.

Un routeur permet de faire communiquer des réseaux IP différents.

Dans ce laboratoire, nous allons créer trois bridges indépendants, mais aucun routeur.

C'est volontaire : nous voulons d'abord comprendre comment communiquent les machines appartenant au même réseau.

---

## 2️⃣ Créer les bridges

Nous allons créer trois bridges : `br1`, `br2` et `br3`.

🧪 **À exécuter :**

```bash
sudo ip link add br1 type bridge
sudo ip link add br2 type bridge
sudo ip link add br3 type bridge

sudo ip link set br1 up
sudo ip link set br2 up
sudo ip link set br3 up
```

### Comprendre les commandes

- `ip link add` crée une interface réseau.
- `type bridge` indique que l'interface créée est un bridge.
- `ip link set` permet de modifier l'état d'une interface.
- `up` active l'interface.

Nous avons donc créé trois commutateurs Ethernet virtuels et les avons activés.

🔎 **Vérification :**

```bash
ip -br link show type bridge
```

👀 **Résultat attendu :**

Tu dois retrouver les trois bridges avec l'état `UP`.

---

## 3️⃣ Créer les neuf machines

Chaque machine sera représentée par un namespace.

🧪 **À exécuter :**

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

La commande `ip netns add` crée un namespace.

Nous avons maintenant neuf environnements réseau isolés.

🔎 **Vérification :**

```bash
ip netns list
```

👀 **Résultat attendu :**

Tu dois retrouver les neuf machines.

---

## 4️⃣ Connecter les machines aux bridges

Nous allons maintenant connecter chaque machine à son bridge.

### Comprendre la configuration de PC1

Observe le schéma : PC1 appartient au réseau 1 et doit être connecté au bridge `br1`.

Nous allons donc créer une paire veth, déplacer une extrémité dans PC1 et connecter l'autre extrémité au bridge.

🧪 **À exécuter pour PC1 :**

```bash
sudo ip link add p1 type veth peer name eth0
sudo ip link set eth0 netns pc1
sudo ip link set p1 master br1
sudo ip link set p1 up
sudo ip netns exec pc1 ip link set lo up
sudo ip netns exec pc1 ip link set eth0 up
```

### Comprendre chaque commande

**1. Créer le câble virtuel**

```bash
sudo ip link add p1 type veth peer name eth0
```

Cette commande crée deux interfaces reliées entre elles : `p1` et `eth0`.

**2. Déplacer eth0 dans PC1**

```bash
sudo ip link set eth0 netns pc1
```

L'interface `eth0` appartient maintenant au namespace PC1.

**3. Connecter p1 au bridge br1**

```bash
sudo ip link set p1 master br1
```

Nous connectons l'autre extrémité du câble au bridge du réseau 1.

**4. Activer les interfaces**

```bash
sudo ip link set p1 up
sudo ip netns exec pc1 ip link set lo up
sudo ip netns exec pc1 ip link set eth0 up
```

Ces commandes activent l'interface du côté Host, l'interface loopback de PC1 et son interface réseau `eth0`.

PC1 est maintenant connecté au bridge `br1`.

### Appliquer la même procédure aux autres machines

Tu viens de comprendre la configuration de PC1.

Pour les huit autres machines, il suffit de reproduire exactement le même principe en suivant le schéma :

- PC2 et PC3 sont connectés à `br1`.
- PC4, PC5 et PC6 sont connectés à `br2`.
- PC7, PC8 et PC9 sont connectés à `br3`.

🧪 **À exécuter pour les huit autres machines :**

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
> **Ne cherche pas à mémoriser toutes ces lignes.** Tu peux revenir à la configuration de PC1 pour comprendre les autres. Le schéma te permet de retrouver les correspondances entre les machines et leurs bridges.

---

# 🧱 Niveau 2 — Configuration des adresses MAC et IPv4

## 5️⃣ Attribuer les adresses MAC

Avant de configurer les adresses IPv4, nous allons nous occuper des adresses MAC.

Une adresse MAC identifie une interface réseau au niveau Ethernet.

Lorsqu'une machine veut communiquer avec une autre machine de son réseau local, elle doit notamment connaître son adresse MAC. IPv4 utilise ARP pour retrouver cette information.

Dans notre laboratoire, nous attribuons explicitement une adresse MAC unique à chaque machine.

**Pourquoi ?**

Parce que chaque interface doit avoir une identité MAC distincte sur son réseau Ethernet. Des adresses identiques peuvent provoquer des conflits et empêcher la communication.

### Comprendre PC1

Pour PC1, nous allons utiliser :

`02:00:00:00:10:01`

La commande suivante attribue cette adresse MAC à son interface `eth0`.

🧪 **À exécuter :**

```bash
sudo ip -n pc1 link set eth0 address 02:00:00:00:10:01
```

Explication :

- `-n pc1` indique que nous travaillons dans le namespace PC1.
- `link set` modifie les propriétés de l'interface.
- `eth0` désigne l'interface concernée.
- `address` permet de définir son adresse MAC.

### Appliquer la même logique aux autres machines

En suivant le schéma, chaque machine reçoit une adresse MAC unique.

🧪 **À exécuter :**

```bash
# Réseau 1
sudo ip -n pc1 link set eth0 address 02:00:00:00:10:01
sudo ip -n pc2 link set eth0 address 02:00:00:00:10:02
sudo ip -n pc3 link set eth0 address 02:00:00:00:10:03

# Réseau 2
sudo ip -n pc4 link set eth0 address 02:00:00:00:20:01
sudo ip -n pc5 link set eth0 address 02:00:00:00:20:02
sudo ip -n pc6 link set eth0 address 02:00:00:00:20:03

# Réseau 3
sudo ip -n pc7 link set eth0 address 02:00:00:00:30:01
sudo ip -n pc8 link set eth0 address 02:00:00:00:30:02
sudo ip -n pc9 link set eth0 address 02:00:00:00:30:03
```

🔎 **Vérification :**

```bash
sudo ip -n pc1 -br link
sudo ip -n pc2 -br link
sudo ip -n pc3 -br link
```

👁️ **Regarde les adresses MAC :** elles doivent être différentes.

> [!NOTE]
> **À retenir :** Linux attribue normalement des adresses MAC automatiquement. Ici, nous les définissons explicitement pour garantir des adresses distinctes dans notre laboratoire.

---

## 6️⃣ Attribuer les adresses IPv4

Nous arrivons maintenant à la configuration IPv4.

### Comprendre la configuration de PC1

D'après le schéma, PC1 doit utiliser :

`192.168.10.10/24`

🧪 **À exécuter :**

```bash
sudo ip -n pc1 addr add 192.168.10.10/24 dev eth0
```

Comprenons cette commande :

- `-n pc1` : l'opération concerne PC1.
- `addr add` : ajoute une adresse IP.
- `192.168.10.10/24` : adresse IPv4 avec son préfixe.
- `dev eth0` : indique l'interface réseau concernée.

Le préfixe `/24` signifie que les 24 premiers bits représentent la partie réseau.

Il correspond au masque :

`255.255.255.0`

Pour PC1, cela donne :

| Information | Valeur |
|---|---|
| Adresse IP | `192.168.10.10` |
| Masque | `255.255.255.0` |
| Préfixe | `/24` |
| Adresse réseau | `192.168.10.0` |
| Première adresse utilisable | `192.168.10.1` |
| Dernière adresse utilisable | `192.168.10.254` |
| Broadcast | `192.168.10.255` |

Tu viens de comprendre comment configurer l'adresse IPv4 d'une machine.

### Configurer les huit autres machines

La procédure est exactement la même.

Tu dois simplement respecter les adresses indiquées dans le schéma.

🧪 **À exécuter :**

```bash
# Réseau 1
sudo ip -n pc1 addr add 192.168.10.10/24 dev eth0
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
sudo ip -n pc3 addr add 192.168.10.30/24 dev eth0

# Réseau 2
sudo ip -n pc4 addr add 192.168.20.10/24 dev eth0
sudo ip -n pc5 addr add 192.168.20.20/24 dev eth0
sudo ip -n pc6 addr add 192.168.20.30/24 dev eth0

# Réseau 3
sudo ip -n pc7 addr add 192.168.30.10/24 dev eth0
sudo ip -n pc8 addr add 192.168.30.20/24 dev eth0
sudo ip -n pc9 addr add 192.168.30.30/24 dev eth0
```

### Vérifier la configuration de PC1

🧪 **À exécuter :**

```bash
sudo ip -n pc1 -4 addr show
```

👀 **Résultat attendu :**

Tu dois retrouver une ligne similaire à :

```text
inet 192.168.10.10/24 scope global eth0
```

Tu peux remplacer `pc1` par le nom d'une autre machine pour vérifier sa configuration.

> [!WARNING]
> **Attention :** si tu exécutes simplement `ip a`, tu affiches les interfaces de ton véritable ordinateur Linux, pas celles des namespaces.
>
> Pour afficher la configuration de PC1, il faut utiliser `sudo ip -n pc1 -4 addr show`.

---

# 🔬 Niveau 3 — Tester les communications réseau

## 7️⃣ Tester la communication entre les machines

Toutes les machines possèdent maintenant une adresse MAC unique et une adresse IPv4.

Nous allons vérifier si elles peuvent communiquer.

### PC1 communique avec PC2

🧪 **À exécuter :**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

Explication :

- `ip netns exec pc1` exécute une commande dans PC1.
- `ping` teste la connectivité avec ICMP.
- `-c 4` demande quatre paquets.
- `192.168.10.20` est l'adresse IP de PC2.

👀 **Résultat attendu :**

Tu dois obtenir des réponses similaires à :

```text
64 bytes from 192.168.10.20: icmp_seq=1 ttl=64 time=...
64 bytes from 192.168.10.20: icmp_seq=2 ttl=64 time=...
64 bytes from 192.168.10.20: icmp_seq=3 ttl=64 time=...
64 bytes from 192.168.10.20: icmp_seq=4 ttl=64 time=...

4 packets transmitted, 4 received, 0% packet loss
```

Les temps affichés peuvent varier.

### Pourquoi ça fonctionne ?

PC1 possède `192.168.10.10/24`.

PC2 possède `192.168.10.20/24`.

Les deux machines appartiennent au réseau `192.168.10.0/24`.

Elles sont également connectées au même bridge `br1`.

PC1 peut donc utiliser ARP pour découvrir l'adresse MAC de PC2, puis lui envoyer ses paquets.

PC2 peut recevoir les paquets et répondre.

> [!IMPORTANT]
> **La communication fonctionne parce que les deux machines appartiennent au même réseau IP et sont connectées au même segment Ethernet.**

### PC1 communique avec PC3

🧪 **À exécuter :**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.30
```

La communication doit également fonctionner pour les mêmes raisons.

### PC1 essaie de joindre PC4

🧪 **À exécuter :**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.20.10
```

Cette fois, la communication doit échouer.

👀 **Résultat possible :**

```text
ping: connect: Le réseau n'est pas accessible
```

### Pourquoi ça ne fonctionne pas ?

PC1 appartient au réseau :

`192.168.10.0/24`

PC4 appartient au réseau :

`192.168.20.0/24`

Ils appartiennent à deux réseaux IP différents.

De plus, ils sont connectés à deux bridges indépendants :

- PC1 est connecté à `br1`.
- PC4 est connecté à `br2`.

Aucun routeur n'a été configuré entre ces réseaux.

> [!IMPORTANT]
> **Conclusion : dans notre architecture, seules les machines du même réseau peuvent communiquer.**

Pour permettre à PC1 de communiquer avec PC4, il faudrait mettre en place du routage.

Nous étudierons cette fonctionnalité dans notre prochain article consacré au routage IP et aux passerelles.

---

# 💥 BREAK — Provoquer des erreurs

Maintenant que les communications fonctionnent, nous allons modifier volontairement certaines configurations.

L'objectif est de comprendre les conséquences d'une mauvaise adresse IP ou d'un mauvais masque.

## 8️⃣ Première erreur : une adresse IP appartenant à un autre réseau

PC1 possède :

`192.168.10.10/24`

PC2 possède normalement :

`192.168.10.20/24`

Nous allons attribuer à PC2 une adresse du réseau 2.

🧪 **À exécuter :**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.20.20/24 dev eth0
```

La première commande supprime les adresses IP de l'interface `eth0` de PC2.

La deuxième lui attribue une nouvelle adresse.

PC2 possède maintenant :

`192.168.20.20/24`

### Tester la communication

🧪 **À exécuter depuis PC1 :**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.20.20
```

La communication doit échouer.

👀 **Résultat possible :**

```text
ping: connect: Le réseau n'est pas accessible
```

### Pourquoi ?

PC1 appartient à `192.168.10.0/24`.

PC2 possède maintenant une adresse appartenant à `192.168.20.0/24`.

PC1 considère donc que PC2 appartient à un autre réseau.

Comme aucune route vers ce réseau n'existe, il ne peut pas le joindre.

### Corriger l'erreur

🧪 **À exécuter :**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
```

PC2 retrouve son adresse initiale.

Teste de nouveau :

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

La communication doit fonctionner.

---

## 9️⃣ Deuxième erreur : des masques différents

Cette fois, nous allons conserver des adresses appartenant à la même plage, mais modifier le masque de PC2.

PC1 possède :

`192.168.10.10/24`

Nous allons attribuer à PC2 :

`192.168.10.200/25`

Avant de tester, comprenons ce que cela change.

### Comprendre le masque /25

Le masque `/25` correspond à :

`255.255.255.128`

Il divise le réseau `192.168.10.0/24` en deux sous-réseaux :

| Sous-réseau | Plage complète | Broadcast |
|---|---|---|
| `192.168.10.0/25` | `.0` à `.127` | `.127` |
| `192.168.10.128/25` | `.128` à `.255` | `.255` |

Les adresses utilisables sont :

- Premier sous-réseau : `.1` à `.126`.
- Deuxième sous-réseau : `.129` à `.254`.

### Ce que pense PC1

PC1 utilise `/24`.

Son réseau est :

`192.168.10.0/24`

Pour PC1, les adresses de `.0` à `.255` appartiennent à son réseau.

Lorsqu'il veut joindre `192.168.10.200`, il considère donc que PC2 se trouve dans son réseau local.

Il va chercher directement l'adresse MAC de PC2 avec ARP.

### Ce que pense PC2

PC2 utilise `/25`.

Son réseau est :

`192.168.10.128/25`

Pour lui, les adresses de son réseau commencent à `.128`.

Or, PC1 possède :

`192.168.10.10`

Cette adresse est en dehors du réseau de PC2.

PC2 considère donc que PC1 appartient à un autre réseau.

Comme aucune route vers ce réseau n'existe, PC2 ne peut pas lui répondre correctement.

> [!IMPORTANT]
> **Nous avons donc deux machines qui ne sont pas d'accord sur leur réseau local.**

### Modifier le masque de PC2

🧪 **À exécuter :**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.200/25 dev eth0
```

### Tester PC1 vers PC2

🧪 **À exécuter :**

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.200
```

La communication ne doit pas aboutir.

PC1 considère PC2 comme une machine locale et lui envoie directement ses paquets.

Mais PC2 considère que l'adresse de PC1 appartient à un autre réseau. Il ne dispose d'aucune route pour lui répondre.

👀 **Résultat possible :**

```text
From 192.168.10.10 icmp_seq=1 Destination Host Unreachable
```

Le résultat exact peut varier selon le comportement du système.

### Tester PC2 vers PC1

🧪 **À exécuter :**

```bash
sudo ip netns exec pc2 ping -c 4 192.168.10.10
```

Cette fois, tu peux obtenir :

```text
ping: connect: Le réseau n'est pas accessible
```

Pourquoi ?

PC2 utilise `/25` et connaît son réseau :

`192.168.10.128/25`

L'adresse de PC1 est `192.168.10.10`, donc elle se trouve en dehors de ce réseau.

PC2 ne possède aucune route lui permettant de joindre PC1.

### Corriger le masque

Nous allons remettre PC2 dans le même sous-réseau que PC1.

🧪 **À exécuter :**

```bash
sudo ip -n pc2 addr flush dev eth0
sudo ip -n pc2 addr add 192.168.10.20/24 dev eth0
```

Teste une dernière fois :

```bash
sudo ip netns exec pc1 ping -c 4 192.168.10.20
```

La communication doit fonctionner.

### Ce qu'il faut retenir

Deux machines peuvent avoir des adresses IP qui se ressemblent, mais appartenir à des sous-réseaux différents à cause de leurs masques.

Le masque détermine comment chaque machine identifie son réseau local.

Il est donc important que les configurations IP soient cohérentes pour permettre une communication correcte.

---

# 🔎 TROUBLESHOOT — Calculer sa propre configuration réseau

## 🔟 Calculer l'adresse réseau de ton ordinateur

Jusqu'à présent, nous avons utilisé des adresses IP choisies pour notre laboratoire.

Maintenant, nous allons observer la configuration réseau de ton véritable ordinateur Linux.

🧪 **À exécuter :**

```bash
ip a
```

Repère ton interface réseau principale, par exemple `wlp2s0` pour le Wi-Fi ou `enp0s31f6` pour Ethernet.

Tu devrais retrouver une ligne similaire à :

```text
inet 192.168.1.20/24 brd 192.168.1.255 scope global wlp2s0
```

Les valeurs seront différentes selon ta configuration.

### Exercice : calcule avant de vérifier

Ne regarde pas immédiatement les autres informations affichées par Linux.

À partir de ton adresse IPv4 et de son préfixe, essaie de déterminer :

1. Ton masque de sous-réseau.
2. Ton adresse réseau.
3. Ton adresse de broadcast.

Par exemple, si ton adresse est :

`192.168.1.20/24`

Tu dois trouver :

- Masque : `255.255.255.0`
- Adresse réseau : `192.168.1.0`
- Broadcast : `192.168.1.255`

Prends le temps de faire les calculs toi-même.

### Vérifier tes résultats

Après avoir terminé tes calculs, retourne dans les informations affichées par :

```bash
ip a
```

Tu pourras comparer :

- Ton adresse IP et son préfixe.
- Ton adresse de broadcast, affichée après `brd`.
- Le masque, que tu peux déduire du préfixe.

Pour vérifier ton adresse réseau, exécute :

```bash
ip route
```

Tu devrais retrouver une ligne similaire à :

```text
192.168.1.0/24 dev wlp2s0 proto kernel scope link src 192.168.1.20
```

Ici, `192.168.1.0/24` indique le réseau directement connecté à ton interface.

Les valeurs et le nom de l'interface peuvent varier.

> [!IMPORTANT]
> **L'objectif est de savoir calculer ces informations avant de demander à Linux de te les afficher.**

---

## 🧹 11. Nettoyer le laboratoire

Lorsque tu as terminé, tu peux simplement redémarrer ton ordinateur Linux.

Les namespaces, bridges et interfaces veth créés pendant ce laboratoire sont temporaires. Ils disparaîtront au redémarrage, sauf si tu les as configurés séparément pour qu'ils persistent.

---

# 🏁 Conclusion du laboratoire

Dans ce laboratoire, tu as construit trois réseaux IPv4 indépendants contenant neuf machines.

Tu as découvert que :

- Une adresse IPv4 identifie une machine au niveau IP.
- Le masque détermine le réseau auquel appartient une adresse.
- L'adresse réseau identifie un sous-réseau.
- L'adresse de broadcast permet de communiquer avec les hôtes du sous-réseau.
- Les adresses MAC sont nécessaires aux communications Ethernet.
- ARP permet de retrouver l'adresse MAC correspondant à une adresse IPv4 sur le réseau local.
- Des configurations IP incohérentes peuvent empêcher une communication.
- Un routeur est nécessaire pour faire communiquer des réseaux différents lorsqu'aucune autre route n'est disponible.

Tu as également appris à provoquer volontairement des erreurs et à comprendre leur origine.

Dans notre prochain article, nous étudierons le routage IP et les passerelles pour permettre à nos trois réseaux de communiquer entre eux.

---

**HEAVYLOCK — Build locks. Learn how they break!**
