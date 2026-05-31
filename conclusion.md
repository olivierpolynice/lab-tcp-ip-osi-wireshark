# Conclusion du lab

Dans ce lab, j’ai analysé la communication réseau d’une VM Windows 11 avec des commandes Windows et Wireshark.

J’ai commencé par vérifier la configuration réseau de la VM avec `ipconfig /all`. Cette commande m’a permis d’identifier l’adresse IP privée de la VM, sa passerelle, son serveur DNS et le fait que DHCP était activé.

Ensuite, j’ai testé la connectivité avec `ping 8.8.8.8`. Ce test a montré que la VM pouvait joindre Internet avec une adresse IP directe, sans dépendre du DNS.

Avec `ping google.com` et `nslookup google.com`, j’ai vérifié le fonctionnement de la résolution DNS. La VM a réussi à transformer un nom de domaine en adresse IP.

Avec `tracert google.com`, j’ai observé que les paquets passent par plusieurs équipements réseau avant d’atteindre leur destination.

Avec `netstat -ano`, j’ai identifié des connexions actives et des ports utilisés, notamment le port 443 pour HTTPS.

Avec `arp -a`, j’ai observé les correspondances entre adresses IP locales et adresses MAC.

Dans Wireshark, j’ai observé plusieurs protocoles :

- ICMP avec la commande `ping` ;
- DNS avec `nslookup` ;
- TCP avec le trafic web ;
- HTTPS sur le port 443 ;
- ARP pour la résolution IP vers adresse MAC.

Ce lab m’a permis de mieux comprendre le fonctionnement de base d’un réseau.

J’ai compris que DNS permet de trouver l’adresse IP d’un nom de domaine, qu’ICMP permet de tester la connectivité, que TCP permet une communication fiable, que HTTPS chiffre les échanges et qu’ARP intervient dans la communication locale grâce aux adresses MAC.

Ce travail renforce mes bases en réseau pour progresser en cybersécurité, administration système et cloud.