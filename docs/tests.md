# Tests et validation du réseau

## 1. Objectif

Cette documentation présente les tests de connectivité et de filtrage réalisés dans Cisco Packet Tracer.

L'objectif est de vérifier le fonctionnement des ACL configurées sur le routeur Cisco 2911 et de valider les politiques de sécurité entre les zones LAN, DMZ et WAN.

Les tests permettent notamment de vérifier :

- La connectivité entre le routeur et le réseau WAN simulé.
- Le blocage du trafic ICMP provenant du LAN.
- Le blocage du trafic ICMP de la DMZ vers le LAN.
- L'autorisation des connexions HTTP et HTTPS depuis le LAN vers le serveur Web de la DMZ.
- Le fonctionnement des règles ACL et de leurs compteurs.

---

## 2. Environnement de test

| Équipement | Adresse IP | Rôle |
|---|---|---|
| PC0 | 192.168.10.10 | Client LAN |
| Server0 | 172.16.0.10 | Serveur Web DMZ |
| PC1 | 8.8.8.2 | PC du WAN simulé |
| Routeur Gi0/0.10 | 192.168.10.254 | Passerelle LAN |
| Routeur Gi0/0.20 | 172.16.0.254 | Passerelle DMZ |
| Routeur Gi0/1 | 8.8.8.1 | Interface WAN |

**Outil utilisé :** Cisco Packet Tracer.

**Remarque :** Le réseau WAN est simulé dans Packet Tracer. Il ne représente pas une connexion réelle à Internet.

---

## 3. Politique de filtrage attendue

| Test | Source | Destination | Résultat attendu |
|---|---|---|---|
| Connectivité WAN | Routeur | PC1 WAN | Autorisé |
| HTTP | PC0 LAN | Server0 DMZ | Autorisé |
| HTTPS | PC0 LAN | Server0 DMZ | Autorisé |
| ICMP | PC0 LAN | PC1 WAN | Bloqué |
| ICMP | Server0 DMZ | PC0 LAN | Bloqué |
| DNS | LAN | Serveur DNS externe | Bloqué par la configuration actuelle, non testé |

---

## 4. Vérification des interfaces du routeur

**Commande utilisée :**

```bash
show ip interface brief
```

Cette commande permet de vérifier l'état des interfaces réseau et de leurs adresses IP.

**Résultat observé :**

Les interfaces suivantes étaient opérationnelles :

- GigabitEthernet0/0.10 : 192.168.10.254 — up/up
- GigabitEthernet0/0.20 : 172.16.0.254 — up/up
- GigabitEthernet0/1 : 8.8.8.1 — up/up

**Statut : PASS**

Les interfaces utilisées dans la topologie sont opérationnelles.

![Router Interfaces](captures/router-interfaces.png)

---

## 5. Tests de connectivité et de filtrage

### 5.1 Connectivité WAN

**Objectif :** Vérifier la connectivité entre le routeur et le PC-WAN.

**Commande exécutée depuis le routeur :**

```bash
ping 8.8.8.2
```

**Résultat observé :**

- 5 paquets envoyés.
- 5 paquets reçus.
- 0 % de perte.

**Statut : PASS**

La connectivité entre le routeur et le PC-WAN est fonctionnelle.

![WAN Connectivity](captures/wan-connectivity.png)

### 5.2 Blocage ICMP depuis le LAN

**Objectif :** Vérifier que les requêtes ICMP provenant du LAN sont bloquées.

**Commande exécutée depuis PC0 :**

```bash
ping 8.8.8.2
```

**Résultat observé :**

Le message suivant apparaît :

```text
Destination host unreachable
```

**Vérification ACL :**

La règle `deny icmp` de l'ACL `FIREWALL_INTERNE` a enregistré 4 correspondances au moment de la vérification.

**Statut : PASS**

Le trafic ICMP provenant du LAN vers le WAN est bloqué conformément à la politique de filtrage.

![LAN ICMP Blocked](captures/lan-icmp-blocked.png)

### 5.3 Blocage ICMP de la DMZ vers le LAN

**Objectif :** Vérifier que le serveur de la DMZ ne peut pas communiquer avec le LAN par ICMP.

**Commande exécutée depuis Server0 :**

```bash
ping 192.168.10.10
```

**Résultat observé :**

Le message suivant apparaît :

```text
Destination host unreachable
```

**Vérification ACL :**

La règle `deny ip` de l'ACL 100 a enregistré 77 correspondances au moment de la vérification.

**Statut : PASS**

Le trafic ICMP provenant de la DMZ vers le LAN est bloqué.

![DMZ ICMP Blocked](captures/dmz-icmp-blocked.png)

### 5.4 Test HTTP

**Objectif :** Vérifier que le client LAN peut accéder au serveur Web de la DMZ en HTTP.

**Action réalisée :**

Depuis le navigateur Web de PC0, accéder à l'adresse :

```text
http://172.16.0.10
```

**Résultat observé :**

La page Web hébergée sur Server0 s'affiche correctement.

**Vérification ACL :**

- FIREWALL_INTERNE — TCP port 80 : 64 matches.
- ACL 100 — TCP established : 12 matches au moment de la vérification.

**Statut : PASS**

L'accès HTTP entre le LAN et le serveur Web de la DMZ est fonctionnel.

![HTTP Test](captures/http-test.png)

### 5.5 Test HTTPS

**Objectif :** Vérifier que le client LAN peut accéder au serveur Web de la DMZ en HTTPS.

**Action réalisée :**

Depuis le navigateur Web de PC0, accéder à l'adresse :

```text
https://172.16.0.10
```

**Résultat observé :**

La page Web du serveur reste accessible.

**Vérification ACL :**

- FIREWALL_INTERNE — TCP port 443 : 35 matches au moment de la vérification.

**Statut : PASS**

L'accès HTTPS est fonctionnel dans la simulation Cisco Packet Tracer.

**Limite :** Ce test confirme l'accessibilité du service HTTPS dans Packet Tracer, mais ne vérifie pas la validité d'un certificat TLS.

![HTTPS Test](captures/https-test.png)

---

## 6. Vérification des listes de contrôle d'accès (ACL)

**Commande utilisée :**

```bash
show access-lists
```

Cette commande permet d'afficher les ACL configurées sur le routeur et leurs compteurs de correspondance (*match counters*).

### 6.1 ACL FIREWALL_INTERNE

Cette ACL contrôle le trafic provenant du LAN.

Règles principales :

- Autorisation du trafic TCP vers le port 80 (HTTP).
- Autorisation du trafic TCP vers le port 443 (HTTPS).
- Blocage du trafic ICMP.
- Blocage des autres trafics IP non explicitement autorisés.

**Compteurs observés :**

| Règle | Nombre de correspondances |
|---|---:|
| TCP port 80 | 64 |
| TCP port 443 | 35 |
| Deny ICMP | 4 |

### 6.2 ACL 100

Cette ACL contrôle le trafic entrant depuis la DMZ vers le routeur.

Elle autorise certains paquets TCP de réponse correspondant à la condition `established`, puis bloque les autres communications IP de la DMZ vers le LAN.

**Compteurs observés :**

| Règle | Nombre de correspondances |
|---|---:|
| TCP established | 12 |
| Deny IP | 77 |

Les compteurs représentent les correspondances observées au moment des tests. Ils peuvent évoluer lors de nouvelles simulations.

![ACL Configuration](captures/acl-configuration.png)

---

## 7. Résumé des résultats

| Test | Résultat obtenu | Statut |
|---|---|---|
| Routeur vers PC-WAN | Connectivité fonctionnelle | PASS |
| LAN vers WAN — ICMP | Trafic bloqué | PASS |
| DMZ vers LAN — ICMP | Trafic bloqué | PASS |
| LAN vers DMZ — HTTP | Page Web accessible | PASS |
| LAN vers DMZ — HTTPS | Page Web accessible | PASS |
| DNS | Non testé | NON TESTÉ |

---

## 8. Limites techniques

Les ACL classiques Cisco sont stateless : elles ne maintiennent pas une véritable table de suivi des connexions.

La commande TCP `established` permet de filtrer certains paquets TCP contenant les flags ACK ou RST.

Cependant, cette méthode ne constitue pas une véritable inspection stateful et ne garantit pas à elle seule qu'un paquet appartient à une connexion légitime précédemment établie.

Le test DNS n'a pas été exécuté. Son blocage est déduit de la configuration actuelle, qui ne contient pas de règle autorisant explicitement le trafic DNS.

Les tests ont été réalisés dans un environnement simulé avec Cisco Packet Tracer. Ils ne remplacent pas une validation sur une infrastructure réelle.

---

## 9. Conclusion

Les tests réalisés dans Cisco Packet Tracer permettent de valider le fonctionnement des principales règles de filtrage configurées sur le routeur.

Les résultats montrent que :

- La connectivité entre le routeur et le PC-WAN est fonctionnelle.
- Le trafic ICMP provenant du LAN vers le WAN est bloqué.
- Le trafic ICMP de la DMZ vers le LAN est bloqué.
- Les connexions HTTP et HTTPS entre le LAN et le serveur Web de la DMZ sont autorisées.
- Les compteurs des ACL confirment que les règles de filtrage ont été sollicitées pendant les tests.

Ce projet permet de mettre en pratique la segmentation réseau avec des VLAN, le routage inter-VLAN et le filtrage du trafic à l'aide des ACL Cisco.

Il constitue une première approche de la sécurisation d'une architecture réseau composée de zones LAN, DMZ et WAN.
