
# Documentation de la topologie réseau

## 1. Présentation

Cette topologie représente une architecture réseau segmentée en plusieurs zones de sécurité :

- LAN : réseau local des utilisateurs.
- DMZ : zone démilitarisée destinée aux serveurs.
- WAN : réseau externe.

## 2. Plan d'adressage IP

| Équipement | Interface | Adresse IP | Masque | Passerelle |
|---|---|---|---|---|
| Routeur | Gi0/0.10 | 192.168.10.254 | 255.255.255.0 | — |
| Routeur | Gi0/0.20 | 172.16.0.254 | 255.255.255.0 | — |
| PC-LAN | — | 192.168.10.10 | 255.255.255.0 | 192.168.10.254 |
| Serveur-DMZ | — | 172.16.0.10 | 255.255.255.0 | 172.16.0.254 |
| Routeur | Gi0/1 (WAN) | 8.8.8.1 | 255.255.255.0 | — |

## 3. Segmentation VLAN

| VLAN | Nom | Réseau |
|---|---|---|
| 10 | LAN | 192.168.10.0/24 |
| 20 | DMZ | 172.16.0.0/24 |

## 4. Routage

Le routage inter-VLAN est assuré par le routeur à l'aide de sous-interfaces configurées avec l'encapsulation IEEE 802.1Q.

## 5. Politique de sécurité

Une ACL étendue est utilisée pour contrôler les communications entre le LAN et la DMZ.

L'objectif est de limiter les communications non autorisées et de protéger le réseau local.

## 6. Remarque

Les informations de cette documentation doivent être vérifiées avec la configuration finale du fichier Packet Tracer.
