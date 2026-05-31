# Observations du lab TCP/IP, OSI et Wireshark

## 1. Configuration réseau

### Commande utilisée

```cmd
ipconfig /all
```

### Pourquoi j’utilise cette commande

J’utilise cette commande pour identifier la configuration réseau complète de ma VM Windows 11.

Elle me permet de voir l’adresse IP, la passerelle, le serveur DNS, l’adresse MAC et l’état du DHCP.

### Résultat observé

- Nom de l’hôte : client
- Carte réseau : Ethernet0
- Adresse IPv4 : 192.168.180.134
- Masque de sous-réseau : 255.255.255.0
- Passerelle par défaut : 192.168.180.2
- DHCP activé : Oui
- Serveur DHCP : 192.168.180.254
- Serveur DNS : 192.168.180.2
- Adresse MAC : masquée

### Analyse personnelle

Ma VM possède une adresse IP privée : `192.168.180.134`.

Cette adresse permet à la VM de communiquer dans le réseau virtuel créé par VMware.

La passerelle par défaut est `192.168.180.2`. Elle permet à la VM de sortir de son réseau local pour accéder à Internet.

Le serveur DNS est aussi `192.168.180.2`. Il permet à la VM de résoudre les noms de domaine comme `google.com`.

Le DHCP est activé. Cela signifie que la VM reçoit automatiquement sa configuration réseau.

### Capture

![Configuration réseau](screenshots/01-ipconfig-all.png)

---

## 2. Test de connectivité IP avec ping

### Commande utilisée

```cmd
ping 8.8.8.8
```

### Pourquoi j’utilise cette commande

J’utilise cette commande pour vérifier si ma VM peut joindre une adresse IP publique sur Internet.

L’adresse `8.8.8.8` correspond à un serveur DNS public de Google. Ici, je teste directement une adresse IP, donc ce test ne dépend pas encore du DNS.

### Résultat observé

- Adresse testée : 8.8.8.8
- Paquets envoyés : 4
- Paquets reçus : 4
- Paquets perdus : 0
- Perte : 0 %
- Temps minimum : 5 ms
- Temps maximum : 18 ms
- Temps moyen : 9 ms
- TTL observé : 128

### Analyse personnelle

Le ping vers `8.8.8.8` fonctionne correctement.

La VM a envoyé 4 paquets ICMP et a reçu 4 réponses. Il n’y a aucune perte de paquets, donc la connectivité IP fonctionne.

Ce test montre que la VM peut sortir vers Internet avec une adresse IP directe.

À ce stade, je sais que la connexion réseau fonctionne, mais je n’ai pas encore vérifié la résolution DNS, car je n’ai pas utilisé de nom de domaine comme `google.com`.

### Capture

![Ping vers 8.8.8.8](screenshots/02-ping-8-8-8.png)

---

## 3. Test DNS avec ping google.com

### Commande utilisée

```cmd
ping google.com
```

### Pourquoi j’utilise cette commande

J’utilise cette commande pour vérifier si ma VM peut résoudre un nom de domaine et joindre la destination.

Contrairement à `ping 8.8.8.8`, ici je n’utilise pas directement une adresse IP. La VM doit d’abord transformer `google.com` en adresse IP grâce au DNS.

### Résultat observé

- Nom testé : google.com
- Adresse IP obtenue : 172.217.22.110
- Paquets envoyés : 4
- Paquets reçus : 4
- Paquets perdus : 0
- Perte : 0 %
- Temps minimum : 5 ms
- Temps maximum : 9 ms
- Temps moyen : 7 ms
- TTL observé : 128

### Analyse personnelle

Le ping vers `google.com` fonctionne correctement.

La VM a d’abord résolu le nom de domaine `google.com` en adresse IP : `172.217.22.110`.

Ensuite, elle a envoyé 4 paquets ICMP et a reçu 4 réponses. Il n’y a aucune perte de paquets.

Ce test montre que la connectivité réseau fonctionne et que la résolution DNS fonctionne aussi.

La différence avec le test précédent est importante : `ping 8.8.8.8` teste surtout la connectivité IP, alors que `ping google.com` vérifie aussi que le DNS est capable de transformer un nom en adresse IP.

### Capture

![Ping vers google.com](screenshots/03-ping-google.png)

---

## 4. Résolution DNS avec nslookup

### Commande utilisée

```cmd
nslookup google.com
```

### Pourquoi j’utilise cette commande

J’utilise cette commande pour interroger directement le serveur DNS configuré sur ma VM.

Contrairement à `ping google.com`, cette commande sert surtout à analyser la résolution DNS. Elle permet de voir quel serveur DNS répond et quelle adresse IP est associée au nom de domaine demandé.

### Résultat observé

- Nom de domaine testé : google.com
- Serveur DNS utilisé : Unknown
- Adresse du serveur DNS : 192.168.180.2
- Adresse IP retournée pour google.com : 172.217.22.142

### Analyse personnelle

La commande `nslookup` permet de vérifier si la résolution DNS fonctionne correctement.

Dans ce test, ma VM demande au serveur DNS de traduire le nom `google.com` en adresse IP.

Le serveur DNS utilisé est `192.168.180.2`, qui correspond au DNS fourni par le réseau virtuel VMware.

Une adresse IP est bien retournée pour `google.com`, ce qui confirme que la résolution DNS fonctionne.

Ce test est plus précis que `ping google.com`, car il se concentre directement sur le fonctionnement du DNS.

### Capture

![Résolution DNS avec nslookup](screenshots/04-nslookup-google.png)

---

## 5. Analyse du chemin réseau avec tracert

### Commande utilisée

```cmd
tracert google.com
```

### Pourquoi j’utilise cette commande

J’utilise cette commande pour voir le chemin suivi par les paquets entre ma VM Windows 11 et le serveur Google.

La commande `tracert` permet d’afficher les différents routeurs traversés avant d’atteindre la destination.

### Résultat observé

- Nom testé : google.com
- Adresse IP obtenue : 142.251.39.206
- Nombre maximum de sauts : 30
- Premier saut observé : 192.168.180.2
- Destination atteinte : oui
- Nombre de sauts visibles jusqu’à la destination : 11
- Plusieurs sauts affichent : `Délai d’attente de la demande dépassé`

### Analyse personnelle

Le premier saut est `192.168.180.2`, qui correspond à la passerelle de ma VM dans le réseau virtuel VMware.

Cela montre que le trafic sort d’abord de la VM vers la passerelle VMware avant d’aller vers Internet.

Plusieurs sauts affichent un délai d’attente dépassé. Ce n’est pas forcément une erreur. Certains routeurs sur Internet bloquent ou ignorent les réponses utilisées par `tracert`.

La destination finale est bien atteinte à l’étape 11 avec l’adresse `142.251.39.206`.

Cette commande montre que la communication vers Google ne se fait pas directement. Les paquets passent par plusieurs équipements réseau avant d’arriver à destination.

### Capture

![Tracert vers google.com](screenshots/05-tracert-google.png)

---

## 6. Analyse des connexions actives avec netstat

### Commande utilisée

```cmd
netstat -ano
```

### Pourquoi j’utilise cette commande

J’utilise cette commande pour afficher les connexions réseau actives de ma VM.

Elle permet de voir les adresses locales, les adresses distantes, les ports utilisés, l’état des connexions et le PID des processus associés.

### Résultat observé

- Adresse locale de la VM : 192.168.180.134
- Connexions TCP observées : oui
- Connexions en écoute : oui
- Connexions établies : oui
- Plusieurs connexions utilisent le port distant : 443

États observés :

- LISTENING
- ESTABLISHED
- CLOSE_WAIT

Exemples observés :

```txt
192.168.180.134:52795  95.101.137.101:443  ESTABLISHED
192.168.180.134:52798  23.58.84.201:443    ESTABLISHED
192.168.180.134:53152  20.184.175.4:443    ESTABLISHED
```

### Analyse personnelle

La commande `netstat -ano` montre que ma VM possède plusieurs connexions réseau actives.

Les lignes avec l’état `ESTABLISHED` indiquent des connexions déjà établies entre ma VM et des serveurs distants.

Le port distant `443` revient plusieurs fois. Ce port correspond généralement au protocole HTTPS, utilisé pour les sites web sécurisés.

Les lignes en `LISTENING` indiquent que certains services de la machine sont en attente de connexions.

Cette commande permet donc de faire le lien entre les communications réseau, les ports utilisés et les processus actifs sur la machine.

### Capture

![Connexions actives avec netstat](screenshots/06-netstat-ano.png)

---

## 7. Analyse de la table ARP

### Commande utilisée

```cmd
arp -a
```

### Pourquoi j’utilise cette commande

J’utilise cette commande pour afficher la table ARP de ma VM.

La table ARP permet de faire le lien entre une adresse IP locale et une adresse MAC. Sur un réseau local, une machine a besoin de l’adresse MAC pour communiquer avec un autre équipement.

### Résultat observé

- Interface utilisée : 192.168.180.134
- Adresse IP de la VM : 192.168.180.134
- Entrées ARP dynamiques observées : oui
- Passerelle visible : 192.168.180.2
- Adresse MAC : masquée pour la publication
- Entrées statiques observées : oui

Exemples d’adresses observées :

```txt
192.168.180.1    dynamique
192.168.180.2    dynamique
224.0.0.22       statique
224.0.0.251      statique
224.0.0.252      statique
255.255.255.255  statique
```

### Analyse personnelle

La commande `arp -a` montre les correspondances connues entre les adresses IP locales et les adresses MAC.

Dans mon cas, la VM utilise l’interface `192.168.180.134`.

Je vois notamment l’adresse `192.168.180.2`, qui correspond à la passerelle de ma VM dans le réseau virtuel VMware. Cette passerelle permet à la VM de sortir vers Internet.

Les entrées dynamiques sont apprises automatiquement grâce au protocole ARP.

Les entrées statiques, comme `224.0.0.22`, `224.0.0.251`, `224.0.0.252` et `255.255.255.255`, correspondent à des adresses spéciales utilisées pour le multicast ou le broadcast.

Cette commande permet donc de comprendre comment la VM associe les adresses IP locales aux adresses MAC pour communiquer sur le réseau local.

### Capture

![Table ARP](screenshots/07-arp-a.png)

---

## 8. Observation du protocole ICMP avec Wireshark

### Filtre utilisé

```txt
icmp
```

### Commande utilisée

```cmd
ping 8.8.8.8
```

### Pourquoi j’utilise ce filtre

J’utilise le filtre `icmp` dans Wireshark pour afficher uniquement les paquets liés au protocole ICMP.

ICMP est le protocole utilisé par la commande `ping`. Il permet de tester si une machine distante répond sur le réseau.

### Résultat observé

- Interface capturée : Ethernet0
- Adresse source de la VM : 192.168.180.134
- Adresse destination : 8.8.8.8
- Protocole observé : ICMP
- Nombre total de paquets affichés : 8
- Echo Request observés : oui
- Echo Reply observés : oui
- Nombre de requêtes envoyées : 4
- Nombre de réponses reçues : 4
- Perte observée : 0 %

### Analyse personnelle

Dans Wireshark, j’ai observé les paquets ICMP générés par la commande `ping 8.8.8.8`.

Les paquets `Echo Request` correspondent aux demandes envoyées par ma VM vers `8.8.8.8`.

Les paquets `Echo Reply` correspondent aux réponses envoyées par `8.8.8.8` vers ma VM.

Sur la capture, on voit bien l’échange entre `192.168.180.134` et `8.8.8.8`. La VM envoie une requête, puis reçoit une réponse.

Comme les 4 requêtes ont reçu une réponse, cela confirme que la connectivité IP fonctionne correctement.

Cette observation permet de faire le lien entre le résultat visible dans CMD et les paquets réellement échangés sur le réseau.

### Capture

![Wireshark ICMP](screenshots/08-wireshark-icmp.png)

---

## 9. Observation du protocole DNS avec Wireshark

### Filtre utilisé

```txt
dns
```

### Commande utilisée

```cmd
nslookup google.com
```

### Pourquoi j’utilise ce filtre

J’utilise le filtre `dns` dans Wireshark pour afficher uniquement les paquets liés à la résolution DNS.

DNS permet de transformer un nom de domaine, comme `google.com`, en adresse IP utilisable par la machine.

### Résultat observé

- Adresse source : 192.168.180.134
- Serveur DNS utilisé : 192.168.180.2
- Nom demandé : google.com / google.com.localdomain
- Requête DNS observée : oui
- Réponse DNS observée : oui
- Protocole utilisé : DNS
- Port utilisé : 53

### Analyse personnelle

Dans Wireshark, j’ai observé une requête DNS envoyée par ma VM vers le serveur DNS `192.168.180.2`.

La VM demande l’adresse IP associée au nom `google.com`.

Le serveur DNS répond ensuite avec une réponse DNS contenant l’adresse IP correspondante.

Cette capture montre concrètement le rôle du DNS : traduire un nom de domaine lisible par l’humain en adresse IP utilisable par les machines.

Ce test complète la commande `nslookup`, car je ne vois pas seulement le résultat dans CMD, je vois aussi les paquets DNS échangés sur le réseau.

### Capture

![Wireshark DNS](screenshots/09-wireshark-dns.png)

---

## 10. Observation du trafic TCP avec Wireshark

### Filtre utilisé

```txt
tcp
```

### Action réalisée

J’ai ouvert une page web depuis la VM afin de générer du trafic réseau.

### Pourquoi j’utilise ce filtre

J’utilise le filtre `tcp` pour afficher les paquets utilisant le protocole TCP.

TCP est un protocole de transport fiable. Il est utilisé par plusieurs services réseau, notamment HTTPS, SSH, FTP et SMTP.

### Résultat observé

- Adresse de la VM : 192.168.180.134
- Protocole observé : TCP
- Trafic TCP observé : oui
- Port distant observé : 443
- Connexions vers des serveurs distants : oui

### Analyse personnelle

Dans Wireshark, j’ai observé du trafic TCP entre ma VM et des serveurs distants.

Le port distant `443` apparaît dans la capture. Ce port est généralement utilisé par HTTPS.

TCP permet d’établir une communication fiable entre deux machines. Dans un fonctionnement normal, une connexion TCP commence par un mécanisme appelé three-way handshake : SYN, SYN-ACK, ACK.

Même si cette capture montre surtout du trafic déjà établi, elle permet de confirmer que ma VM utilise TCP pour communiquer avec des services web.

### Capture

![Wireshark TCP](screenshots/10-wireshark-tcp.png)

---

## 11. Observation du trafic HTTPS sur le port 443

### Filtre utilisé

```txt
tcp.port == 443
```

### Action réalisée

J’ai ouvert une page web en HTTPS depuis ma VM afin de générer du trafic sécurisé.

### Pourquoi j’utilise ce filtre

J’utilise ce filtre pour afficher uniquement les paquets TCP liés au port 443.

Le port 443 est utilisé par HTTPS, qui est la version sécurisée de HTTP.

### Résultat observé

- Adresse de la VM : 192.168.180.134
- Port distant observé : 443
- Protocole observé : TCP / TLSv1.3
- Trafic HTTPS observé : oui
- Données applicatives observées : oui
- Contenu lisible directement : non

### Analyse personnelle

Dans Wireshark, j’ai observé du trafic réseau utilisant le port `443`.

Ce trafic correspond à HTTPS. On voit aussi du trafic TLSv1.3, ce qui montre que les échanges sont chiffrés.

Même si Wireshark permet de voir les paquets, les adresses IP, les ports et le protocole utilisé, le contenu de la communication n’est pas lisible directement parce qu’il est protégé par TLS.

Cette étape montre qu’il est possible d’identifier une communication HTTPS sans pouvoir lire les données échangées.

### Capture

![HTTPS sur le port 443](screenshots/11-wireshark-https-443.png)

---

## 12. Observation du protocole ARP avec Wireshark

### Filtre utilisé

```txt
arp
```

### Commande utilisée

```cmd
ping 192.168.180.2
```

### Pourquoi j’utilise ce filtre

J’utilise le filtre `arp` pour observer les paquets ARP sur le réseau local.

ARP permet de trouver l’adresse MAC associée à une adresse IP locale.

### Résultat observé

- Adresse de la VM : 192.168.180.134
- Passerelle testée : 192.168.180.2
- Protocole observé : ARP
- Requêtes ARP observées : oui
- Message observé : `Who has 192.168.180.2? Tell 192.168.180.1`
- Adresse MAC : masquée pour la publication

### Analyse personnelle

Dans Wireshark, j’ai observé des requêtes ARP sur le réseau local VMware.

Le message `Who has 192.168.180.2?` signifie qu’une machine cherche à connaître l’adresse MAC correspondant à l’adresse IP `192.168.180.2`.

ARP est nécessaire pour communiquer sur un réseau local, car les machines utilisent les adresses MAC au niveau Ethernet.

Cette capture montre que, même si on utilise principalement des adresses IP dans les commandes, la communication locale repose aussi sur les adresses MAC.

### Capture

![Wireshark ARP](screenshots/12-wireshark-arp.png)