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
# Tests de validation du pare-feu

## 1. Connectivité WAN

**Test :** Depuis le routeur, exécuter `ping 8.8.8.2`.

**Résultat :** 5 paquets envoyés, 5 reçus.

**Statut :** PASS — La connectivité entre le routeur et le PC-WAN est fonctionnelle.

## 2. Blocage ICMP depuis le LAN

**Test :** Depuis PC0 (LAN), exécuter `ping 8.8.8.2`.

**Résultat :** Destination host unreachable.

**Vérification ACL :** FIREWALL_INTERNE — `deny icmp` : 4 matches.

**Statut :** PASS — Le trafic ICMP provenant du LAN est bloqué conformément à la politique de sécurité.

## 3. Blocage DMZ vers LAN

**Test :** Depuis Server0 (DMZ), exécuter `ping 192.168.10.10`.

**Résultat :** Destination host unreachable.

**Vérification ACL :** ACL 100 — `deny ip` : 4 matches.

**Statut :** PASS — Les communications initiées depuis la DMZ vers le LAN sont bloquées.

## 4. Tests HTTP et HTTPS

**Statut :** À tester.

## 5. Conclusion

Les tests réalisés confirment le fonctionnement des règles ACL de filtrage ICMP depuis le LAN et de blocage du trafic provenant de la DMZ vers le LAN. Les tests HTTP/HTTPS restent à effectuer.
