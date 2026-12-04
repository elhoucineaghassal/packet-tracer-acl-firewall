# Tests et validation du réseau

## 1. Objectif

Cette section présente les tests de connectivité et de filtrage réalisés dans Cisco Packet Tracer.

## 2. Tests prévus

| Test | Source | Destination | Résultat attendu |
|---|---|---|---|
| HTTP | LAN | Réseau externe | Autorisé |
| HTTPS | LAN | Réseau externe | Autorisé |
| ICMP | LAN | Réseau externe | Bloqué |
| DNS | LAN | Serveur DNS externe | Bloqué par la configuration actuelle |
| Trafic DMZ vers LAN | DMZ | LAN | Bloqué |

## 3. Vérification des ACL

Commande utilisée :

```bash
show access-lists
```

Cette commande permet de consulter les règles ACL et leurs compteurs de correspondance.

## 4. Résultats expérimentaux

À compléter après l'exécution des tests dans Cisco Packet Tracer.

Des captures d'écran seront ajoutées pour documenter les résultats.

## 5. Limites

Les ACL classiques sont stateless. La commande `established` permet un filtrage TCP basé sur les flags ACK/RST, mais ne constitue pas une véritable inspection stateful.
