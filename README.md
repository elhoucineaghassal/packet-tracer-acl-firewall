# Network Security Lab – ACL Firewall & Traffic Filtering

## 1. Présentation du projet

Ce projet consiste à concevoir et à configurer une architecture réseau sécurisée à l'aide de Cisco Packet Tracer.

L'objectif principal est de contrôler les communications entre trois zones réseau : un réseau local (LAN), une zone démilitarisée (DMZ) et un réseau externe simulé (WAN), en utilisant des ACL étendues (Access Control Lists).

Ce laboratoire met en pratique la segmentation réseau, le filtrage du trafic et l'analyse des communications TCP.

## 2. Objectifs

- Concevoir une architecture réseau composée de LAN, DMZ et WAN.
- Configurer les VLANs et le routage inter-VLAN.
- Mettre en place des ACL étendues.
- Autoriser les communications HTTP et HTTPS depuis le LAN vers le serveur Web de la DMZ.
- Bloquer le trafic ICMP provenant du LAN.
- Bloquer les communications ICMP de la DMZ vers le LAN.
- Étudier le fonctionnement et les limites des ACL stateless.
- Simuler le filtrage de certains paquets TCP retour avec le mécanisme `established`.
- Vérifier les règles de sécurité à l'aide des compteurs ACL.

## 3. Environnement technique

| Outil / Technologie | Utilisation |
|---|---|
| Cisco Packet Tracer | Simulation de l'architecture réseau |
| Cisco IOS | Configuration des équipements réseau |
| Extended ACL | Filtrage du trafic IP |
| VLAN 10 / VLAN 20 | Segmentation réseau |
| Router-on-a-Stick | Routage inter-VLAN |
| TCP / ICMP | Analyse et tests de connectivité |
| HTTP / HTTPS | Tests des services Web |

## 4. Architecture réseau

L'architecture comprend trois zones principales :

- **LAN :** réseau local des utilisateurs (192.168.10.0/24).
- **DMZ :** zone hébergeant le serveur Web (172.16.0.0/24).
- **WAN :** réseau externe simulé (8.8.8.0/24).

Le routage inter-VLAN est assuré par un routeur Cisco à l'aide de sous-interfaces et de l'encapsulation IEEE 802.1Q.

Le réseau WAN est utilisé uniquement pour les besoins de simulation dans Packet Tracer. Il ne représente pas une connexion réelle à Internet.

Pour plus de détails, consulter [docs/topologie.md](docs/topologie.md).

## 5. Politique de sécurité

Les règles de filtrage mises en place comprennent :

- Autorisation du trafic HTTP (TCP/80) provenant du LAN.
- Autorisation du trafic HTTPS (TCP/443) provenant du LAN.
- Blocage du trafic ICMP provenant du LAN.
- Blocage du trafic IP non autorisé de la DMZ vers le LAN.
- Autorisation de certains paquets TCP retour à l'aide du mot-clé `established`.

**Limite technique :** Le mécanisme `established` vérifie les indicateurs ACK ou RST des paquets TCP. Il s'agit d'un filtrage stateless et non d'une véritable inspection stateful.

## 6. Tests et validation

Les tests suivants ont été réalisés dans Cisco Packet Tracer :

| Test | Résultat | Statut |
|---|---|---|
| Routeur vers PC-WAN | Connectivité réussie | PASS |
| LAN vers WAN (ICMP) | Trafic bloqué | PASS |
| DMZ vers LAN (ICMP) | Trafic bloqué | PASS |
| LAN vers serveur Web (HTTP) | Page Web accessible | PASS |
| LAN vers serveur Web (HTTPS) | Page Web accessible | PASS |
| Vérification des ACL | Compteurs de correspondance observés | PASS |

### Vérification des ACL

Les compteurs observés lors des tests comprennent :

- FIREWALL_INTERNE – TCP/80 : 64 matches.
- FIREWALL_INTERNE – TCP/443 : 35 matches.
- FIREWALL_INTERNE – ICMP deny : 4 matches.
- ACL 100 – TCP established : 12 matches.
- ACL 100 – Deny IP : 77 matches au moment de la vérification.

Ces compteurs correspondent aux observations effectuées pendant les tests et peuvent évoluer lors de nouvelles exécutions.

Les captures d'écran sont disponibles dans `docs/captures/`.

Les détails des scénarios de test sont documentés dans [docs/tests.md](docs/tests.md).

## 7. Structure du projet

```text
packet-tracer-acl-firewall/
├── README.md
├── packet-tracer/
│   └── firewall-acl.pkt
├── configs/
│   ├── router-config.txt
│   └── switch-config.txt
└── docs/
    ├── topologie.md
    ├── tests.md
    └── captures/
        ├── Screenshot Packet Tracer.png
        ├── acl-configuration.png
        ├── dmz-icmp-blocked.png
        ├── http-test.png
        ├── https-test.png
        ├── lan-icmp-blocked.png
        ├── router-interfaces.png
        └── wan-connectivity.png
```

## 8. Auteur

**Elhoucine Aghassal**

Master – Cybersécurité des Réseaux et des Systèmes d'Information (CRSI)

GitHub : https://github.com/elhoucineaghassal

---

*Projet académique réalisé dans le cadre de l'apprentissage de la sécurité des réseaux, de la segmentation VLAN et du filtrage du trafic avec des ACL étendues.*
