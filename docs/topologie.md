# Documentation de la topologie réseau

## 1. Présentation

Ce projet consiste à concevoir et sécuriser une infrastructure réseau simulée avec Cisco Packet Tracer.

L'architecture est organisée en trois zones :

- **LAN** : réseau local destiné aux utilisateurs.
- **DMZ** : zone démilitarisée hébergeant un serveur.
- **WAN** : réseau externe simulé par un PC.

L'objectif est de segmenter le réseau et de contrôler les communications à l'aide de VLAN et d'ACL étendues.

## 2. Équipements utilisés

| Équipement | Rôle |
|---|---|
| Routeur Cisco 2911 | Routage inter-VLAN et filtrage |
| Switch Cisco 2960 | Commutation et segmentation VLAN |
| PC0 | Poste utilisateur LAN |
| Server0 | Serveur situé dans la DMZ |
| PC1 | Machine externe simulant le WAN |

## 3. Plan d'adressage IP

| Équipement | Interface | Adresse IP | Masque | Passerelle |
|---|---|---|---|---|
| Routeur | Gi0/0.10 | 192.168.10.254 | 255.255.255.0 | — |
| Routeur | Gi0/0.20 | 172.16.0.254 | 255.255.255.0 | — |
| Routeur | Gi0/1 (WAN) | 8.8.8.1 | 255.255.255.0 | — |
| PC0 (LAN) | FastEthernet | 192.168.10.10 | 255.255.255.0 | 192.168.10.254 |
| Server0 (DMZ) | FastEthernet | 172.16.0.10 | 255.255.255.0 | 172.16.0.254 |
| PC1 (WAN) | À vérifier | À vérifier | À vérifier | À vérifier |

*Remarque : l'adresse IP de PC1 doit être relevée directement dans Packet Tracer. Le réseau WAN est simulé dans ce laboratoire.*

## 4. Segmentation VLAN

Deux VLAN sont configurés sur le switch :

| VLAN | Nom | Réseau | Port du switch |
|---|---|---|---|
| 10 | LAN | 192.168.10.0/24 | Fa0/1 |
| 20 | DMZ | 172.16.0.0/24 | Fa0/2 |

Le port GigabitEthernet0/1 du switch est configuré en mode trunk afin de transporter les VLAN 10 et 20 vers le routeur.

## 5. Routage inter-VLAN

Le routage inter-VLAN est assuré par le routeur Cisco 2911 selon le principe Router-on-a-Stick.

L'interface GigabitEthernet0/0 est configurée avec deux sous-interfaces :

- Gi0/0.10 : encapsulation IEEE 802.1Q pour le VLAN 10.
- Gi0/0.20 : encapsulation IEEE 802.1Q pour le VLAN 20.

Chaque sous-interface possède une adresse IP servant de passerelle aux équipements de son réseau.

## 6. Politique de sécurité

Plusieurs ACL étendues sont utilisées pour contrôler les communications :

- **ACL 100** : bloque les communications initiées depuis la DMZ vers le LAN.
- **FIREWALL_INTERNE** : autorise le trafic TCP HTTP (port 80) et HTTPS (port 443) provenant du LAN, bloque les requêtes ICMP et refuse les autres trafics IP.
- **RETOUR_WEB** : utilise le mot-clé `established` pour autoriser certains paquets TCP de retour vers le LAN.

La configuration `established` constitue une méthode de filtrage stateless et ne remplace pas un véritable pare-feu stateful.

## 7. Objectifs du laboratoire

- Segmenter le réseau avec les VLAN.
- Assurer le routage inter-VLAN.
- Contrôler les flux entre LAN, DMZ et WAN.
- Autoriser certains services réseau et bloquer les communications non autorisées.
- Vérifier le fonctionnement des ACL à travers des tests de connectivité.

## 8. Remarque

Les résultats des tests et les paramètres définitifs doivent être vérifiés directement dans le fichier Packet Tracer avant de considérer la documentation comme finale.
