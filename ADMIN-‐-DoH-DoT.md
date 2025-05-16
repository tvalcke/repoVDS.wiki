> les chiffres notés entre [] correspondent aux numéros des sources d’où provient l’information

# DNS, DoH et DoT : Sécurisation de la résolution DNS en administration réseau

Le DNS (Domain Name System) est un service fondamental du réseau, chargé de la résolution des noms de domaine en adresses IP. Cependant, le protocole DNS historique (RFC 1034, RFC 1035) transmet les requêtes en clair sur le réseau, ce qui pose des problèmes de confidentialité, de sécurité et de filtrage. Pour répondre à ces enjeux, deux protocoles de chiffrement ont émergé : ```DNS over TLS``` (DoT) et ```DNS over HTTPS``` (DoH). Ce document présente leur fonctionnement, leurs différences et leurs implications pour l’administration réseau.

---

## 1. Fonctionnement du DNS traditionnel

- **Ports utilisés** : 53/UDP (principalement), 53/TCP (pour les requêtes volumineuses ou la zone de transfert).
- **Principe** : Lorsqu’un client (poste utilisateur, serveur) doit résoudre un nom de domaine, il envoie une requête DNS à un résolveur. Cette requête, et la réponse, transitent en clair sur le réseau.
- **Problèmes** :
  - **Confidentialité** : Toute personne ou équipement sur le chemin réseau (FAI, proxy, attaquant en MITM) peut intercepter ou analyser les requêtes DNS.
  - **Intégrité** : Risque d’empoisonnement de cache DNS (DNS cache poisoning) ou d’attaques de type spoofing.
  - **Censure/filtrage** : Les opérateurs réseau peuvent bloquer ou rediriger certains domaines.

---

## 2. DNSSEC : Authentification, pas de chiffrement

- **But** : Authentifier les réponses DNS à l’aide de signatures numériques (RFC 4033, RFC 4034, RFC 4035).
- **Limite** : DNSSEC ne chiffre pas les échanges, il ne protège donc pas la confidentialité des requêtes[4][3].

---

## 3. DoT (DNS over TLS)

- **Principe** : Chiffre les requêtes DNS entre le client et le résolveur à l’aide du protocole TLS (RFC 7858, RFC 8310).
- **Port utilisé** : 853/TCP exclusivement[3][6].
- **Avantages** :
  - Chiffrement de bout en bout entre le client et le résolveur.
  - Facile à filtrer ou surveiller (port dédié).
- **Inconvénients** :
  - Facile à bloquer sur un réseau restrictif (il suffit de filtrer le port 853).
  - Moins discret que DoH (le trafic DNS reste identifiable comme tel).
- **Cas d’usage** : Idéal pour les équipements réseau (routeurs, firewalls), ou pour chiffrer tout le trafic DNS d’un réseau local.

---


