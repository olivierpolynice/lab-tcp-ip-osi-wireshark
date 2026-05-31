# Commandes utilisées dans le lab

## 1. Configuration réseau complète

```cmd
ipconfig /all
```

Cette commande permet d’afficher la configuration réseau complète de la VM : adresse IP, passerelle, DNS, DHCP et adresse MAC.

---

## 2. Test de connectivité IP

```cmd
ping 8.8.8.8
```

Cette commande permet de vérifier si la VM peut joindre une adresse IP publique sur Internet.

---

## 3. Test DNS avec ping

```cmd
ping google.com
```

Cette commande permet de vérifier si la VM peut résoudre un nom de domaine et joindre la destination.

---

## 4. Résolution DNS

```cmd
nslookup google.com
```

Cette commande permet d’interroger directement le serveur DNS configuré sur la VM.

---

## 5. Analyse du chemin réseau

```cmd
tracert google.com
```

Cette commande permet d’afficher les routeurs traversés entre la VM et la destination.

---

## 6. Connexions actives

```cmd
netstat -ano
```

Cette commande permet d’afficher les connexions réseau actives, les ports utilisés et les PID associés.

---

## 7. Table ARP

```cmd
arp -a
```

Cette commande permet d’afficher les correspondances entre adresses IP locales et adresses MAC.

---

## 8. Filtres Wireshark utilisés

```txt
icmp
dns
tcp
tcp.port == 443
arp
```

Ces filtres permettent d’observer uniquement certains types de trafic dans Wireshark.