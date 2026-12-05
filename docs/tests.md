# Tests et validation du réseau

## 1. Objectif

Cette section présente les tests de connectivité et de filtrage réalisés dans Cisco Packet Tracer afin de vérifier le fonctionnement des ACL configurées sur le routeur.

## 2. Politique de filtrage prévue

| Test | Source | Destination | Résultat attendu |
|---|---|---|---|
| HTTP | LAN | Serveur Web DMZ | Autorisé |
| HTTPS | LAN | Serveur Web DMZ | Autorisé |
| ICMP | LAN | Réseau WAN | Bloqué |
| DNS | LAN | Serveur DNS externe | Bloqué par la configuration actuelle |
| ICMP | DMZ | LAN | Bloqué |

**Remarque :** Le test DNS n'a pas été exécuté. Son blocage est déduit des règles ACL actuelles, qui n'autorisent pas le trafic DNS.

## 3. Vérification des ACL

Commande utilisée :

```bash
show access-lists
```

Cette commande permet de consulter les règles ACL ainsi que leurs compteurs de correspondance (*match counters*).

## 4. Résultats expérimentaux

### 4.1 Connectivité WAN

**Test :** Depuis le routeur, exécuter :

```bash
ping 8.8.8.2
```

**Résultat :** 5 paquets envoyés, 5 reçus (100 %).

**Statut :** PASS — La connectivité entre le routeur et le PC-WAN est fonctionnelle.

### 4.2 Blocage ICMP depuis le LAN

**Test :** Depuis PC0, exécuter :

```bash
ping 8.8.8.2
```

**Résultat :** Destination host unreachable.

**Vérification ACL :** FIREWALL_INTERNE — `deny icmp` : 4 matches.

**Statut :** PASS — Le trafic ICMP provenant du LAN est bloqué.

### 4.3 Blocage ICMP de la DMZ vers le LAN

**Test :** Depuis Server0, exécuter :

```bash
ping 192.168.10.10
```

**Résultat :** Destination host unreachable.

**Vérification ACL :** ACL 100 — `deny ip` : 77 matches au moment de la vérification.

**Statut :** PASS — Le trafic ICMP de la DMZ vers le LAN est bloqué.

### 4.4 Test HTTP

**Test :** Depuis PC0, accéder à :

```text
http://172.16.0.10
```

**Résultat :** La page Web du serveur s'affiche correctement.

**Vérification ACL :**
- FIREWALL_INTERNE — TCP port 80 : 64 matches.
- ACL 100 — TCP established : 12 matches au moment de la vérification.

**Statut :** PASS — L'accès HTTP entre le LAN et le serveur Web de la DMZ est fonctionnel.

### 4.5 Test HTTPS

**Test :** Depuis PC0, accéder à :

```text
https://172.16.0.10
```

**Résultat :** La page Web du serveur reste accessible.

**Vérification ACL :** FIREWALL_INTERNE — TCP port 443 : 35 matches.

**Statut :** PASS — L'accès HTTPS est fonctionnel dans la simulation Packet Tracer.

**Limite :** Ce test confirme l'accessibilité HTTPS dans Packet Tracer, mais ne vérifie pas la validité d'un certificat TLS.

## 5. Limites

Les ACL classiques Cisco sont stateless : elles ne maintiennent pas une véritable table de suivi des connexions.

La commande `established` permet d'autoriser certains paquets TCP contenant les flags ACK ou RST. Elle ne constitue donc pas une véritable inspection stateful.

Le test DNS n'a pas été exécuté. Son blocage est attendu d'après la configuration actuelle.

## 6. Conclusion

Les tests réalisés montrent que :

- La connectivité entre le routeur et le PC-WAN est fonctionnelle.
- Le trafic ICMP provenant du LAN vers le WAN est bloqué.
- Le trafic ICMP de la DMZ vers le LAN est bloqué.
- Les accès HTTP et HTTPS entre le LAN et le serveur Web de la DMZ sont fonctionnels.

La règle TCP `established` permet le passage de certains paquets de réponse TCP. Cette méthode reste un filtrage stateless et ne remplace pas un pare-feu stateful.
