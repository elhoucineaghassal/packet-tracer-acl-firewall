# Network Security Lab – ACL Firewall & Traffic Filtering

## 1. Présentation du projet

Ce projet consiste à concevoir et configurer une architecture réseau sécurisée à l'aide de Cisco Packet Tracer.

L'objectif principal est de contrôler les communications entre un réseau local (LAN), une zone démilitarisée (DMZ) et un réseau externe (WAN), en utilisant des ACL étendues (Access Control Lists).

## 2. Objectifs

- Concevoir une architecture réseau avec LAN, DMZ et WAN.
- Configurer les VLANs et le routage inter-VLAN.
- Mettre en place des ACL étendues.
- Autoriser les services HTTP et HTTPS.
- Bloquer certains flux ICMP.
- Étudier les limites des ACL stateless.
- Simuler le filtrage du trafic retour TCP.
- Vérifier et analyser les règles de sécurité.

## 3. Environnement technique

| Outil | Utilisation |
|---|---|
| Cisco Packet Tracer | Simulation réseau |
| Cisco IOS | Configuration des équipements |
| Extended ACL | Filtrage du trafic IP |
| VLAN | Segmentation réseau |
| ICMP / TCP | Tests de connectivité |

## 4. Architecture réseau

L'architecture comprend trois zones principales :

- **LAN :** réseau des utilisateurs.
- **DMZ :** zone hébergeant les serveurs.
- **WAN :** réseau externe.

Les détails de la topologie et du plan d'adressage seront disponibles dans `docs/topologie.md`.

## 5. Sécurité et filtrage

Les mécanismes étudiés dans ce laboratoire comprennent :

- Filtrage HTTP (TCP/80).
- Filtrage HTTPS (TCP/443).
- Blocage des requêtes ICMP.
- Restriction des communications entre LAN et DMZ.
- Analyse des flux TCP retour avec le mécanisme `established`.

## 6. Structure du projet

```text
packet-tracer-acl-firewall/
├── README.md
├── packet-tracer/
│   └── network-security-lab.pkt
├── configs/
│   ├── router-config.txt
│   └── switch-config.txt
└── docs/
    ├── topologie.md
    ├── tests.md
    └── captures/
```

## 7. Tests et validation

Les tests suivants seront documentés avec leurs résultats et captures d'écran :

- Connectivité LAN.
- Connectivité LAN vers DMZ.
- Accès HTTP.
- Accès HTTPS.
- Blocage ICMP.
- Vérification des ACL.
- Analyse du trafic TCP retour.
- Vérification du service DNS.

Les résultats seront ajoutés après validation dans Cisco Packet Tracer.

## 8. Auteur

**Elhoucine Aghassal**

Master – Cybersécurité des Réseaux et des Systèmes d'Information (CRSI)

GitHub : [elhoucineaghassal](https://github.com/elhoucineaghassal)

---

*Projet académique réalisé dans le cadre de l'apprentissage de la sécurité des réseaux et du filtrage du trafic.*
