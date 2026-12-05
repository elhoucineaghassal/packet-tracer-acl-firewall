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

**Résultat :** 5 paquets envoyés, 5 reçus (100 %).

**Statut :** PASS — La connectivité entre le routeur et le PC-WAN est fonctionnelle.

## 2. Blocage ICMP depuis le LAN

**Test :** Depuis PC0, exécuter `ping 8.8.8.2`.

**Résultat :** Destination host unreachable.

**Vérification ACL :** FIREWALL_INTERNE — `deny icmp` : 4 matches.

**Statut :** PASS — Le trafic ICMP provenant du LAN est bloqué.

## 3. Blocage DMZ vers LAN

**Test :** Depuis Server0, exécuter `ping 192.168.10.10`.

**Résultat :** Destination host unreachable.

**Vérification ACL :** ACL 100 — `deny ip` : 77 matches au moment de la vérification.

**Statut :** PASS — Le trafic non autorisé de la DMZ vers le LAN est bloqué.

## 4. Test HTTP

**Test :** Depuis PC0, accéder à `http://172.16.0.10`.

**Résultat :** La page Web du serveur s'affiche correctement.

**Vérification ACL :**
- FIREWALL_INTERNE — TCP port 80 : 64 matches.
- ACL 100 — TCP established : 12 matches au moment de la vérification.

**Statut :** PASS — L'accès HTTP est fonctionnel.

## 5. Test HTTPS

**Test :** Depuis PC0, accéder à `https://172.16.0.10`.

**Résultat :** La page Web du serveur reste accessible.

**Vérification ACL :** FIREWALL_INTERNE — TCP port 443 : 35 matches.

**Statut :** PASS — L'accès HTTPS est fonctionnel dans la simulation Packet Tracer.

**Limite :** Ce test confirme l'accessibilité HTTPS dans Packet Tracer, mais ne vérifie pas la validité d'un certificat TLS.

## 6. Conclusion

Les tests réalisés montrent que les règles ACL autorisent le trafic Web HTTP/HTTPS depuis le LAN, bloquent le trafic ICMP provenant du LAN et limitent les communications initiées depuis la DMZ vers le LAN.

La règle TCP `established` permet le passage de certains paquets de réponse TCP. Cette méthode reste un filtrage stateless et ne remplace pas un pare-feu stateful.
