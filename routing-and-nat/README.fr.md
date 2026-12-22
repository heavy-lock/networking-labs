# HEAVYLOCK — Lab réseau 03 : NAT IPv4 et dépannage réseau

🇬🇧 [Read the English version](https://github.com/heavy-lock/networking-labs/blob/main/ipv4-nat/README.md)

**Niveau :** Débutant · **Durée estimée :** 1 h 30 à 2 h · **Environnement :** Linux (Ubuntu 22.04 / 24.04, Debian 12 / 13)

---

## 🎯 Objectif du lab

Dans ce lab, tu vas construire un réseau virtuel isolé sur ta machine Linux pour comprendre le fonctionnement du NAT IPv4.

Tu vas apprendre à :

- Comprendre pourquoi le NAT est utilisé dans les réseaux IPv4.
- Construire un routeur Linux avec des espaces de noms réseau.
- Configurer des interfaces réseau virtuelles et un bridge Linux.
- Activer le routage IPv4.
- Configurer le SNAT et MASQUERADE.
- Comprendre le PAT (Port Address Translation).
- Configurer le DNAT pour rediriger les connexions entrantes.
- Observer les paquets réseau avec `tcpdump`.
- Examiner les connexions suivies avec `conntrack`.
- Diagnostiquer les problèmes courants de routage et de NAT.

L'objectif n'est pas seulement de faire fonctionner le NAT. Tu vas aussi apprendre à l'observer et à diagnostiquer ses problèmes.

---

## 🧠 1. Comprendre le NAT

NAT signifie **Network Address Translation**, ou traduction d'adresses réseau.

Il permet à un équipement réseau, généralement un routeur, de modifier certaines informations d'adresse IP dans les paquets qui le traversent.

Imaginons un ordinateur qui possède cette adresse IP privée :

```text
192.168.1.10
```

Il souhaite communiquer avec un serveur :

```text
203.0.113.10
```

Le routeur peut remplacer l'adresse source privée de l'ordinateur par sa propre adresse WAN.

**Avant le NAT :**

```text
Source      : 192.168.1.10
Destination : 203.0.113.10
```

**Après le NAT :**

```text
Source      : 203.0.113.1
Destination : 203.0.113.10
```

Le serveur voit l'adresse du routeur plutôt que l'adresse privée du client.

Le routeur conserve les informations de la connexion afin de pouvoir transmettre la réponse au bon client.

🧠 **Comprendre la différence :**

- Le routage détermine où un paquet doit être envoyé.
- Le NAT modifie certaines informations d'adresse dans un paquet.

Le NAT et le routage sont liés, mais ce ne sont pas la même chose.

---

## 🧪 2. Préparer l'environnement

Nous allons utiliser les espaces de noms réseau Linux (*network namespaces*).

Un namespace réseau fournit un environnement réseau isolé avec ses propres interfaces, adresses IP, routes et paramètres réseau.

Nous allons créer quatre namespaces :

| Namespace | Rôle |
|---|---|
| `r` | Routeur Linux |
| `c1` | Client 1 |
| `c2` | Client 2 |
| `srv` | Serveur distant |

### Installer les outils nécessaires

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo apt update
sudo apt install -y iproute2 iptables conntrack tcpdump python3 curl iputils-ping
```

👀 **Utilité des outils :**

| Outil | Utilité |
|---|---|
| `ip` | Configurer les interfaces réseau et les namespaces |
| `iptables` | Configurer les règles NAT |
| `conntrack` | Examiner les connexions suivies |
| `tcpdump` | Capturer les paquets réseau |
| `python3` | Démarrer un petit serveur HTTP |
| `curl` | Tester les connexions HTTP |
| `ping` | Tester la connectivité IP |

---

## 🗺️ 3. Comprendre la topologie réseau

Nous allons construire le réseau suivant :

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
        │    Routeur r   │
        │                │
        │  LAN : .1      │
        │  WAN : .1      │
        │                │
        └───────┬────────┘
                │
                │
                 WAN
           203.0.113.0/24
                │
        ┌───────┴───────┐
        │ Serveur distant│
        │ 203.0.113.10  │
        └───────────────┘
```

Adressage IP :

| Équipement | Interface | Adresse IPv4 |
|---|---|---|
| Routeur | LAN | `192.168.1.1/24` |
| Client 1 | `c1-eth0` | `192.168.1.10/24` |
| Client 2 | `c2-eth0` | `192.168.1.20/24` |
| Routeur | WAN | `203.0.113.1/24` |
| Serveur | `srv-eth0` | `203.0.113.10/24` |

**Remarque :** `203.0.113.0/24` est un réseau réservé à la documentation et aux exemples. Il ne représente pas une véritable connexion Internet.

---

## 🧪 4. Créer les espaces de noms réseau

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns add r
sudo ip netns add c1
sudo ip netns add c2
sudo ip netns add srv
```

👀 **Vérifier les namespaces :**

```bash
sudo ip netns list
```

Résultat attendu :

```text
srv
c2
c1
r
```

🧠 **Comprendre :**

Chaque namespace possède sa propre pile réseau.

Cela nous permet de simuler plusieurs machines indépendantes sur un seul ordinateur Linux.

---

## 🧪 5. Créer les interfaces réseau virtuelles

Nous allons utiliser des paires Ethernet virtuelles, appelées paires `veth`.

Une paire `veth` fonctionne comme un câble réseau virtuel : les paquets envoyés d'une extrémité arrivent à l'autre extrémité.

### Créer la connexion du client 1

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip link add c1-eth0 type veth peer name r-c1
sudo ip link set c1-eth0 netns c1
sudo ip link set r-c1 netns r
```

### Créer la connexion du client 2

```bash
sudo ip link add c2-eth0 type veth peer name r-c2
sudo ip link set c2-eth0 netns c2
sudo ip link set r-c2 netns r
```

### Créer la connexion entre le routeur et le serveur

```bash
sudo ip link add r-srv type veth peer name srv-eth0
sudo ip link set r-srv netns r
sudo ip link set srv-eth0 netns srv
```

🧠 **Comprendre :**

Nous avons maintenant trois connexions virtuelles :

- Client 1 ↔ Routeur
- Client 2 ↔ Routeur
- Routeur ↔ Serveur

Le routeur utilisera ces interfaces pour relier les différents réseaux.

---

## 🧪 6. Configurer le réseau LAN du routeur

Les deux clients doivent appartenir au même réseau local.

Nous allons créer un bridge Linux dans le namespace du routeur.

Un bridge relie plusieurs interfaces réseau au niveau 2, comme le ferait un commutateur Ethernet.

### Créer le bridge

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip -n r link add br-lan type bridge
```

### Ajouter les interfaces des clients au bridge

```bash
sudo ip -n r link set r-c1 master br-lan
sudo ip -n r link set r-c2 master br-lan
```

### Attribuer l'adresse LAN du routeur

```bash
sudo ip -n r addr add 192.168.1.1/24 dev br-lan
```

### Activer les interfaces

```bash
sudo ip -n r link set lo up
sudo ip -n r link set br-lan up
sudo ip -n r link set r-c1 up
sudo ip -n r link set r-c2 up
```

👀 **Vérifier la configuration :**

```bash
sudo ip -n r -br addr
```

Tu dois retrouver des entrées similaires à :

```text
br-lan    UP    192.168.1.1/24
r-c1      UP
r-c2      UP
```

🧠 **Comprendre :**

L'adresse `192.168.1.1` appartient au bridge et servira de passerelle par défaut pour le LAN.

Les deux clients sont connectés au même réseau local grâce à ce bridge.

---

## 🧪 7. Configurer l'interface WAN du routeur

Le routeur doit également posséder une interface connectée au réseau du serveur.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip -n r addr add 203.0.113.1/24 dev r-srv
sudo ip -n r link set r-srv up
```

👀 **Vérifier les interfaces :**

```bash
sudo ip -n r -br addr
```

Tu dois maintenant retrouver :

```text
br-lan    UP    192.168.1.1/24
r-srv     UP    203.0.113.1/24
```

🧠 **Comprendre :**

Le routeur possède maintenant deux connexions réseau :

- `br-lan` : connectée au LAN.
- `r-srv` : connectée au réseau WAN.

Il peut recevoir des paquets du LAN et les transmettre vers le WAN.

---

## 🧪 8. Configurer les clients

Nous allons attribuer une adresse IP à chaque client.

### Client 1

🧪 **À exécuter dans le terminal principal de Linux :**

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

👀 **Vérifier les routes du client 1 :**

```bash
sudo ip -n c1 route
```

Résultat attendu :

```text
default via 192.168.1.1 dev c1-eth0
192.168.1.0/24 dev c1-eth0 proto kernel scope link
```

🧠 **Comprendre :**

La route par défaut indique au client d'envoyer les paquets destinés à d'autres réseaux vers `192.168.1.1`.

Cette adresse appartient à notre routeur.

---

## 🧪 9. Configurer le serveur

Le serveur doit posséder une adresse IP dans le réseau WAN.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip -n srv addr add 203.0.113.10/24 dev srv-eth0
sudo ip -n srv link set lo up
sudo ip -n srv link set srv-eth0 up
```

👀 **Vérifier l'interface du serveur :**

```bash
sudo ip -n srv -br addr
```

Résultat attendu :

```text
srv-eth0    UP    203.0.113.10/24
```

🧠 **Important :**

Nous ne configurons volontairement pas de route par défaut sur le serveur.

Il peut recevoir des paquets du réseau WAN, mais il ne sait pas comment retourner vers le réseau privé `192.168.1.0/24`.

Cette situation va nous permettre de comprendre l'utilité du NAT.

---

## 🧪 10. Activer le routage IPv4

Avant de configurer le NAT, le routeur doit être capable de transmettre les paquets entre ses interfaces.

Linux ne transmet pas automatiquement les paquets IPv4 entre les interfaces.

Nous devons activer le transfert IPv4.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r sysctl -w net.ipv4.ip_forward=1
```

👀 **Résultat attendu :**

```text
net.ipv4.ip_forward = 1
```

Vérifier la valeur :

```bash
sudo ip netns exec r sysctl net.ipv4.ip_forward
```

🧠 **Comprendre :**

- `0` : le transfert IPv4 est désactivé.
- `1` : le transfert IPv4 est activé.

Le routeur peut maintenant transmettre les paquets IPv4 entre le LAN et le WAN.

**Important :** activer le transfert IPv4 ne configure pas automatiquement le NAT.

---

## 🧪 11. Tester le réseau avant le NAT

Vérifions maintenant que les équipements communiquent correctement.

### Tester la passerelle depuis le client 1

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec c1 ping -c 4 192.168.1.1
```

👀 **Résultat attendu :**

```text
4 packets transmitted, 4 received
```

### Tester la communication entre les clients

```bash
sudo ip netns exec c1 ping -c 4 192.168.1.20
```

Cela doit fonctionner puisque les deux clients appartiennent au même LAN.

### Tester le serveur distant

```bash
sudo ip netns exec c1 ping -c 4 203.0.113.10
```

La communication doit échouer ou expirer.

🧠 **Pourquoi ?**

Le paquet peut atteindre le serveur, mais celui-ci ne possède pas de route pour retourner vers `192.168.1.10`.

Il ne sait pas comment envoyer sa réponse au client.

Nous allons résoudre ce problème avec le NAT.

---

# 🔥 PARTIE 2 — CONFIGURER LE NAT

## 🧪 12. Démarrer un serveur HTTP

Nous allons démarrer un petit serveur HTTP dans le namespace `srv`.

Il nous permettra de tester les connexions avec `curl`.

🧪 **Ouvre un deuxième terminal Linux.**

Exécute :

```bash
sudo ip netns exec srv python3 -m http.server 80 --bind 203.0.113.10
```

👀 **Résultat attendu :**

```text
Serving HTTP on 203.0.113.10 port 80
```

Laisse ce terminal ouvert.

Le serveur HTTP attend maintenant des connexions.

---

## 🧪 13. Configurer le SNAT

SNAT signifie **Source Network Address Translation**, ou traduction de l'adresse source.

Il permet de modifier l'adresse IP source d'un paquet.

Dans notre lab, nous allons remplacer l'adresse privée du client par l'adresse WAN du routeur.

### Ajouter la règle SNAT

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o r-srv -j SNAT --to-source 203.0.113.1
```

🧠 **Comprendre la commande :**

| Élément | Signification |
|---|---|
| `iptables` | Outil de gestion des règles de filtrage et de NAT |
| `-t nat` | Sélectionne la table NAT |
| `-A POSTROUTING` | Ajoute une règle dans la chaîne POSTROUTING |
| `-s 192.168.1.0/24` | Correspond aux paquets provenant du LAN |
| `-o r-srv` | Correspond aux paquets sortant par l'interface WAN |
| `-j SNAT` | Applique une traduction de l'adresse source |
| `--to-source 203.0.113.1` | Définit l'adresse source après traduction |

### Tester la connexion HTTP

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

👀 **Résultat attendu :**

Tu dois recevoir une réponse HTTP contenant le contenu du répertoire du serveur.

Regarde maintenant le terminal où tourne le serveur HTTP.

Tu devrais voir une requête provenant de :

```text
203.0.113.1
```

🧠 **Comprendre :**

Le serveur ne voit plus l'adresse privée `192.168.1.10`.

Il voit l'adresse WAN du routeur : `203.0.113.1`.

Le routeur utilise le suivi des connexions pour transmettre la réponse au bon client.

C'est le fonctionnement du SNAT.

---

## 🧪 14. Comprendre MASQUERADE

MASQUERADE est une autre méthode de traduction de l'adresse source.

Elle ressemble au SNAT, mais récupère automatiquement l'adresse de l'interface de sortie.

Elle est particulièrement utile lorsque l'adresse de l'interface peut changer, par exemple avec une connexion Internet dont l'adresse est attribuée dynamiquement.

### Supprimer la règle SNAT précédente

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r iptables -t nat -F POSTROUTING
```

Cette commande supprime les règles de la chaîne POSTROUTING de la table NAT dans notre routeur.

### Ajouter une règle MASQUERADE

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o r-srv -j MASQUERADE
```

### Tester à nouveau

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

La connexion doit fonctionner.

🧠 **SNAT ou MASQUERADE ?**

| SNAT | MASQUERADE |
|---|---|
| Adresse source définie manuellement | Adresse récupérée automatiquement |
| Adapté aux adresses IP statiques | Adapté aux adresses IP dynamiques |
| Utilise `--to-source` | Utilise `-j MASQUERADE` |

**À retenir :** les deux permettent de traduire l'adresse source. Le choix dépend de la configuration réseau.

---

## 🧪 15. Comprendre le PAT

PAT signifie **Port Address Translation**.

Il permet à plusieurs connexions de partager une même adresse IP traduite en utilisant les numéros de ports pour les différencier.

C'est un mécanisme couramment utilisé par les routeurs domestiques.

Imaginons deux clients :

```text
Client 1 : 192.168.1.10
Client 2 : 192.168.1.20
```

Les deux souhaitent communiquer avec le même serveur :

```text
203.0.113.10
```

Le routeur peut traduire les deux adresses privées vers :

```text
203.0.113.1
```

Il doit cependant conserver des correspondances distinctes pour chaque connexion.

### Préparer le test

Assure-toi que la règle MASQUERADE de l'étape précédente est toujours active.

Ouvre un nouveau terminal pour le client 1.

🧪 **Terminal du client 1 :**

```bash
sudo ip netns exec c1 python3 -c 'import socket,time; s=socket.socket(); s.bind(("192.168.1.10",40000)); s.connect(("203.0.113.10",80)); print("Client 1 connecté"); time.sleep(45)'
```

Ouvre un autre terminal pour le client 2.

🧪 **Terminal du client 2 :**

```bash
sudo ip netns exec c2 python3 -c 'import socket,time; s=socket.socket(); s.bind(("192.168.1.20",40000)); s.connect(("203.0.113.10",80)); print("Client 2 connecté"); time.sleep(45)'
```

Les deux clients essaient d'utiliser le même port source : `40000`.

### Examiner les connexions

🧪 **À exécuter dans un autre terminal Linux :**

```bash
sudo ip netns exec r conntrack -L -p tcp
```

👀 **Que faut-il observer ?**

Tu dois retrouver des informations sur les connexions TCP entre les clients et le serveur.

Les deux clients partagent la même adresse WAN après traduction, mais le routeur doit conserver des correspondances distinctes pour leurs connexions.

Selon la traduction et les ports disponibles, un port source peut être modifié pour éviter une collision.

🧠 **Comprendre :**

Le PAT permet à plusieurs appareils de partager une seule adresse IP traduite.

Il utilise les informations de connexion, notamment les ports TCP ou UDP, pour différencier les communications.

---

## 🧪 16. Observer les paquets avec tcpdump

Nous allons maintenant observer ce qui se passe réellement sur le réseau.

`tcpdump` permet de capturer les paquets qui circulent sur une interface réseau.

### Capturer les paquets sur l'interface WAN

🧪 **Ouvre un autre terminal Linux :**

```bash
sudo ip netns exec r tcpdump -ni r-srv
```

Laisse la capture tourner.

Dans un autre terminal, envoie une requête HTTP depuis le client 1 :

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

👀 **Que faut-il observer ?**

Sur l'interface WAN du routeur, tu dois voir des paquets impliquant :

```text
203.0.113.1
```

et :

```text
203.0.113.10
```

L'adresse source privée du client a été remplacée par l'adresse WAN du routeur.

### Capturer les paquets sur le client

Ouvre un autre terminal et exécute :

```bash
sudo ip netns exec c1 tcpdump -ni c1-eth0
```

Envoie une nouvelle requête HTTP.

🧠 **Comparer les captures :**

Sur l'interface du client, tu peux observer les paquets utilisant l'adresse privée du client.

Sur l'interface WAN du routeur, tu peux observer les paquets après la traduction de l'adresse source.

C'est une manière concrète d'observer le fonctionnement du NAT.

Pour arrêter une capture, appuie sur :

```text
CTRL + C
```

---

# 🔥 PARTIE 3 — LE NAT DESTINATION (DNAT)

## 🧪 17. Comprendre le DNAT

DNAT signifie **Destination Network Address Translation**, ou traduction de l'adresse de destination.

Contrairement au SNAT, qui modifie l'adresse source, le DNAT modifie l'adresse de destination.

Il est notamment utilisé pour rediriger les connexions entrantes vers un serveur situé dans un réseau privé.

Exemple :

Une machine distante contacte :

```text
203.0.113.1:8080
```

Le routeur redirige la connexion vers :

```text
192.168.1.10:80
```

Le serveur situé dans le LAN reçoit alors la connexion.

C'est ce qu'on appelle la **redirection de port** (*port forwarding*).

---

## 🧪 18. Démarrer un serveur HTTP dans le LAN

Nous allons démarrer un deuxième serveur HTTP, cette fois dans le namespace `c1`.

🧪 **Ouvre un nouveau terminal Linux :**

```bash
sudo ip netns exec c1 python3 -m http.server 80 --bind 192.168.1.10
```

👀 **Résultat attendu :**

```text
Serving HTTP on 192.168.1.10 port 80
```

Laisse ce terminal ouvert.

---

## 🧪 19. Configurer la règle DNAT

Nous allons configurer le routeur pour rediriger les connexions TCP reçues sur son interface WAN, destinées au port `8080`, vers le serveur HTTP `192.168.1.10:80`.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r iptables -t nat -A PREROUTING -i r-srv -p tcp --dport 8080 -j DNAT --to-destination 192.168.1.10:80
```

🧠 **Comprendre la commande :**

| Élément | Signification |
|---|---|
| `-t nat` | Sélectionne la table NAT |
| `-A PREROUTING` | Ajoute une règle dans la chaîne PREROUTING |
| `-i r-srv` | Correspond aux paquets arrivant par l'interface WAN |
| `-p tcp` | Correspond aux paquets TCP |
| `--dport 8080` | Correspond au port de destination 8080 |
| `-j DNAT` | Applique une traduction de l'adresse de destination |
| `--to-destination 192.168.1.10:80` | Redirige vers le serveur du LAN |

### Tester la redirection

Nous allons utiliser le namespace `srv` comme machine distante.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec srv curl --max-time 5 http://203.0.113.1:8080/
```

👀 **Résultat attendu :**

Tu dois recevoir une réponse HTTP provenant du serveur lancé dans `c1`.

Regarde le terminal où tourne le serveur HTTP de `c1`.

Tu devrais voir la requête reçue.

🧠 **Comprendre :**

Le serveur distant a contacté l'adresse WAN du routeur.

Le routeur a modifié l'adresse de destination et transmis la connexion au serveur situé dans le LAN.

La réponse revient par le routeur, qui effectue la traduction inverse grâce au suivi de connexion.

---

# 🔎 PARTIE 4 — DIAGNOSTIQUER LES ERREURS

## 🧪 20. Vérifier les règles NAT

Nous devons pouvoir examiner les règles configurées sur le routeur.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r iptables -t nat -L -n -v
```

👀 **Que faut-il observer ?**

Tu dois retrouver les chaînes suivantes :

```text
PREROUTING
INPUT
OUTPUT
POSTROUTING
```

La chaîne `POSTROUTING` contient notre règle SNAT ou MASQUERADE.

La chaîne `PREROUTING` contient notre règle DNAT.

Les compteurs de paquets et d'octets permettent de voir si les règles sont utilisées.

---

## 🧪 21. Examiner les connexions avec conntrack

`conntrack` permet d'examiner les connexions suivies par le noyau Linux.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r conntrack -L
```

👀 **Que faut-il observer ?**

Tu peux retrouver des informations concernant :

- Le protocole utilisé.
- L'adresse source.
- L'adresse de destination.
- Les ports source et destination.
- Les informations de traduction NAT.

🧠 **Comprendre :**

Le routeur conserve les informations des connexions afin de pouvoir appliquer la traduction inverse aux paquets de réponse.

Ce suivi permet aux clients de recevoir les réponses après l'application du NAT.

---

## 🧪 22. Vérifier le transfert IPv4

Une erreur fréquente consiste à configurer une règle NAT sans activer le transfert IPv4.

Vérifions la configuration actuelle.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r sysctl net.ipv4.ip_forward
```

Résultat attendu :

```text
net.ipv4.ip_forward = 1
```

### Simuler une erreur

Désactivons temporairement le transfert IPv4 :

```bash
sudo ip netns exec r sysctl -w net.ipv4.ip_forward=0
```

Teste maintenant la connexion HTTP depuis le client 1 :

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

La connexion doit échouer.

### Corriger le problème

```bash
sudo ip netns exec r sysctl -w net.ipv4.ip_forward=1
```

Relance le test HTTP.

La connexion doit fonctionner à nouveau.

🧠 **À retenir :**

Une règle NAT ne suffit pas.

Le routeur doit également être autorisé à transmettre les paquets IPv4 entre ses interfaces.

---

## 🧪 23. Simuler une mauvaise règle NAT

Imaginons que nous ayons configuré le NAT sur la mauvaise interface de sortie.

Commençons par supprimer les règles POSTROUTING.

🧪 **À exécuter dans le terminal principal de Linux :**

```bash
sudo ip netns exec r iptables -t nat -F POSTROUTING
```

Ajoutons maintenant une règle volontairement incorrecte :

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o br-lan -j MASQUERADE
```

Nous avons utilisé `br-lan` au lieu de `r-srv`.

Testons la connexion :

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

La connexion doit échouer.

### Diagnostiquer le problème

Examinons les règles NAT :

```bash
sudo ip netns exec r iptables -t nat -L POSTROUTING -n -v
```

Vérifions les interfaces du routeur :

```bash
sudo ip -n r -br addr
```

Tu dois identifier `r-srv` comme l'interface connectée au réseau du serveur.

### Corriger la règle

Supprimons la mauvaise règle :

```bash
sudo ip netns exec r iptables -t nat -F POSTROUTING
```

Ajoutons la bonne règle :

```bash
sudo ip netns exec r iptables -t nat -A POSTROUTING -s 192.168.1.0/24 -o r-srv -j MASQUERADE
```

Testons à nouveau :

```bash
sudo ip netns exec c1 curl --max-time 5 http://203.0.113.10/
```

La connexion doit maintenant fonctionner.

🧠 **À retenir :**

Une mauvaise interface de sortie peut empêcher une règle NAT de correspondre aux paquets.

Il faut toujours vérifier les interfaces et les routes avant de modifier les règles au hasard.

---

## 🧠 24. Comprendre les chaînes NAT

Les règles NAT sont organisées dans différentes chaînes.

Voici les principales chaînes utilisées dans ce lab :

| Chaîne | Rôle |
|---|---|
| `PREROUTING` | Modifie la destination avant la décision de routage |
| `POSTROUTING` | Modifie la source avant que le paquet quitte le routeur |
| `OUTPUT` | Traite les paquets générés localement par le routeur |

Dans ce lab :

- Le DNAT est configuré dans `PREROUTING`.
- Le SNAT et MASQUERADE sont configurés dans `POSTROUTING`.

**Important :** les règles de la table NAT sont principalement consultées lors de la création d'une nouvelle connexion. Les paquets suivants utilisent les informations de suivi de connexion déjà établies.

C'est pourquoi modifier une règle NAT ne change pas nécessairement immédiatement le comportement d'une connexion existante.

---

# 🔎 PARTIE 5 — VÉRIFICATIONS ET NETTOYAGE

## 🧪 25. Vérifier l'ensemble du réseau

Avant de terminer, vérifions les éléments importants de notre lab.

### Vérifier les namespaces

```bash
sudo ip netns list
```

### Vérifier les interfaces du routeur

```bash
sudo ip -n r -br addr
```

### Vérifier les routes du client 1

```bash
sudo ip -n c1 route
```

### Vérifier le transfert IPv4

```bash
sudo ip netns exec r sysctl net.ipv4.ip_forward
```

### Vérifier les règles NAT

```bash
sudo ip netns exec r iptables -t nat -L -n -v
```

### Vérifier les connexions suivies

```bash
sudo ip netns exec r conntrack -L
```

---

## 🧪 26. Nettoyer le lab

Avant de supprimer les namespaces, arrête les serveurs HTTP et les éventuels scripts Python encore actifs.

Utilise `CTRL + C` dans les terminaux où ils tournent.

Retourne ensuite dans ton terminal principal de Linux.

🧪 **Supprimer les namespaces :**

```bash
sudo ip netns del c1
sudo ip netns del c2
sudo ip netns del srv
sudo ip netns del r
```

👀 **Vérifier le nettoyage :**

```bash
sudo ip netns list
```

Si la liste est vide, le lab a été supprimé.

🧠 **Comprendre :**

La suppression des namespaces supprime également leurs interfaces réseau virtuelles et le bridge créé dans le namespace du routeur.

Les interfaces physiques de ta machine n'ont pas été modifiées.

---

## 🎯 27. Ce que tu dois avoir appris

À la fin de ce lab, tu dois être capable d'expliquer :

- Pourquoi le NAT est utilisé dans les réseaux IPv4.
- La différence entre le routage et le NAT.
- Pourquoi un routeur doit activer `net.ipv4.ip_forward`.
- Le fonctionnement du SNAT.
- La différence entre SNAT et MASQUERADE.
- Le fonctionnement du PAT.
- Le fonctionnement du DNAT.
- Le rôle de `PREROUTING` et `POSTROUTING`.
- Comment observer les paquets avec `tcpdump`.
- Comment examiner les connexions avec `conntrack`.
- Comment diagnostiquer des problèmes de routage et de NAT.

---

## 🔎 28. Pour aller plus loin

Essaie ces exercices sans chercher immédiatement la solution.

**Exercice 1 — Ajouter un autre client**

Ajoute un troisième client au réseau LAN.

Configure son adresse IP et vérifie qu'il peut accéder au serveur distant grâce au NAT.

**Exercice 2 — Mauvaise passerelle**

Modifie volontairement la passerelle par défaut du client 1.

Observe le résultat avec `ping`, `curl` et `ip route`.

**Exercice 3 — Désactiver le NAT**

Supprime la règle MASQUERADE.

Observe ce qui se passe lorsque le client essaie de joindre le serveur.

**Exercice 4 — Mauvaise destination DNAT**

Modifie l'adresse IP de destination dans la règle DNAT.

Observe les symptômes et trouve le problème.

**Exercice 5 — Analyse des paquets**

Utilise `tcpdump` sur plusieurs interfaces pour comparer les paquets avant et après la traduction NAT.

---

**HEAVYLOCK — Build locks. Learn how they break!**
