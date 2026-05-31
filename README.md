# Lab Réseau — Analyse TCP/IP, OSI, ports et protocoles avec Wireshark

## 1. Présentation

Ce lab a pour objectif d’analyser le fonctionnement des protocoles réseau de base à travers des commandes Windows et l’outil Wireshark.

J’ai réalisé ce lab dans une machine virtuelle Windows 11 afin de travailler dans un environnement isolé et d’éviter d’exposer les informations de mon PC principal.

Les protocoles étudiés sont :

- ICMP
- DNS
- TCP
- HTTPS / TLS
- ARP

Le lab permet aussi de comprendre le rôle de l’adresse IP, de l’adresse MAC, des ports, de DHCP et de NAT.

---

## 2. Objectifs

À la fin de ce lab, je dois être capable de :

- identifier la configuration réseau d’une machine ;
- tester la connectivité réseau ;
- distinguer une adresse IP privée d’une adresse IP publique ;
- comprendre le rôle d’une adresse MAC ;
- comprendre le rôle des ports ;
- observer un ping ICMP dans Wireshark ;
- observer une résolution DNS ;
- identifier du trafic TCP ;
- identifier du trafic HTTPS sur le port 443 ;
- observer une requête ARP ;
- expliquer le rôle de NAT.

---

## 3. Environnement

- Système : Windows 11
- Virtualisation : VMware
- Mode réseau : NAT
- Outils :
  - Invite de commandes Windows
  - Wireshark
  - Microsoft Edge
  - Visual Studio Code

---

## 4. Rappels théoriques

### Modèle OSI

| Couche | Nom | Exemple |
|---|---|---|
| 7 | Application | HTTP, DNS, SMTP |
| 6 | Présentation | TLS, chiffrement |
| 5 | Session | Gestion de session |
| 4 | Transport | TCP, UDP |
| 3 | Réseau | IP, ICMP |
| 2 | Liaison | Ethernet, MAC, ARP |
| 1 | Physique | câble, Wi-Fi |

### Modèle TCP/IP

| Couche TCP/IP | Exemples |
|---|---|
| Application | HTTP, DNS, SSH |
| Transport | TCP, UDP |
| Internet | IP, ICMP |
| Accès réseau | Ethernet, Wi-Fi, ARP |

---

## 5. Commandes utilisées

```cmd
ipconfig /all
ping 8.8.8.8
ping google.com
nslookup google.com
tracert google.com
netstat -ano
arp -a
```

---

## 6. Filtres Wireshark utilisés

```txt
icmp
dns
tcp
tcp.port == 443
arp
```

---

## 7. Captures réalisées

Les captures sont disponibles dans le dossier `screenshots`.

| N° | Capture | Description |
|---|---|---|
| 01 | `01-ipconfig-all.png` | Configuration réseau de la VM |
| 02 | `02-ping-8-8-8.png` | Test de connectivité vers 8.8.8.8 |
| 03 | `03-ping-google.png` | Test DNS avec ping google.com |
| 04 | `04-nslookup-google.png` | Résolution DNS avec nslookup |
| 05 | `05-tracert-google.png` | Analyse du chemin réseau |
| 06 | `06-netstat-ano.png` | Connexions actives |
| 07 | `07-arp-a.png` | Table ARP |
| 08 | `08-wireshark-icmp.png` | Observation ICMP |
| 09 | `09-wireshark-dns.png` | Observation DNS |
| 10 | `10-wireshark-tcp.png` | Observation TCP |
| 11 | `11-wireshark-https-443.png` | Observation HTTPS sur le port 443 |
| 12 | `12-wireshark-arp.png` | Observation ARP |

---

## 8. Structure du projet

```txt
lab-tcp-ip-osi-wireshark/
│
├── README.md
├── commands.md
├── observations.md
├── conclusion.md
│
├── screenshots/
│   ├── 01-ipconfig-all.png
│   ├── 02-ping-8-8-8.png
│   ├── 03-ping-google.png
│   ├── 04-nslookup-google.png
│   ├── 05-tracert-google.png
│   ├── 06-netstat-ano.png
│   ├── 07-arp-a.png
│   ├── 08-wireshark-icmp.png
│   ├── 09-wireshark-dns.png
│   ├── 10-wireshark-tcp.png
│   ├── 11-wireshark-https-443.png
│   └── 12-wireshark-arp.png
│
└── captures/
```

---

## 9. Résumé des observations

### Configuration réseau

La VM possède une adresse IP privée dans le réseau virtuel VMware. Elle utilise une passerelle et un serveur DNS fournis par VMware.

### ICMP

La commande `ping 8.8.8.8` a permis de vérifier que la VM peut joindre une adresse IP publique. Dans Wireshark, ce trafic apparaît sous forme de paquets ICMP Echo Request et Echo Reply.

### DNS

Avec `ping google.com` et `nslookup google.com`, j’ai vérifié que la résolution DNS fonctionne. Dans Wireshark, on observe les requêtes et réponses DNS entre la VM et le serveur DNS.

### TCP

Avec Wireshark, j’ai observé du trafic TCP généré lors de l’ouverture d’une page web. TCP permet une communication fiable entre deux machines.

### HTTPS

Le filtre `tcp.port == 443` m’a permis d’observer du trafic HTTPS. Le contenu n’est pas lisible directement, car il est chiffré avec TLS.

### ARP

Avec `arp -a` et Wireshark, j’ai observé le rôle d’ARP dans le réseau local. ARP permet d’associer une adresse IP locale à une adresse MAC.

---

## 10. Fichiers complémentaires

- `commands.md` : liste des commandes utilisées
- `observations.md` : observations détaillées pour chaque étape
- `conclusion.md` : conclusion du lab
- `screenshots/` : captures d’écran du lab

---

## 11. Conclusion

Ce lab m’a permis de mieux comprendre le fonctionnement de base d’un réseau.

J’ai observé comment une machine obtient sa configuration réseau, comment elle teste la connectivité, comment elle résout un nom de domaine, comment elle communique avec des serveurs distants et comment Wireshark permet d’analyser les paquets échangés.

Ce travail renforce mes bases en réseau pour progresser en cybersécurité, administration système et cloud.