# Fonctionnement du DNS

Le DNS (Domain Name System) est un système qui permet de traduire des noms de domaine faciles à retenir (comme `www.example.com`) en adresses IP que les ordinateurs utilisent pour communiquer (comme `192.0.2.1`).

---

## La hiérarchie des noms de domaine
- **Racine (.)** : C’est le point de départ de tout, il est souvent invisible.
- **TLD (Top-Level Domain)** : Les extensions comme `.com`, `.org`, ou `.be`.
- **Domaines de second niveau** : Ce sont les noms basiques, comme `example.com`.
- **Sous-domaines** : Des subdivisions comme `blog.example.com`.

---

## Les rôles des serveurs DNS
1. **Serveur racine** : Il sait où trouver les serveurs des TLD.
2. **Serveur TLD** : Il gère les domaines d’une extension spécifique (par exemple, `.com`).
3. **Serveur autoritaire** : Il donne la réponse finale, comme l’adresse IP associée à un domaine.
4. **Serveur récursif** : C’est lui qui fait le boulot en interrogeant les autres serveurs et en ramenant la réponse.

---

## Les protocoles utilisés
- **DNS sur UDP (port 53)** : Le plus rapide et utilisé pour la majorité des requêtes.
- **DNS sur TCP (port 53)** : Pour les transferts de données volumineuses.
- **DNS over HTTPS (DoH)** et **DNS over TLS (DoT)** : Des versions sécurisées pour protéger la vie privée.

---

## La délégation DNS
La gestion des domaines est répartie grâce à la délégation :
- Par exemple, le TLD `.com` délègue la gestion de `example.com` à un serveur spécifique.
- Les **enregistrements NS (Name Server)** indiquent quels serveurs sont responsables.

---

## Le reverse DNS (rDNS)
C’est l’inverse du DNS classique : on part d’une adresse IP pour retrouver un nom de domaine.  
C’est utile pour vérifier l’identité des serveurs (notamment pour les e-mails) et diagnostiquer des problèmes réseau. Le reverse DNS utilise des zones spéciales comme **"in-addr.arpa"** (IPv4) et **"ip6.arpa"** (IPv6).

---

## Les types d’enregistrements DNS
- **A** : Associe un nom à une adresse IPv4.
- **AAAA** : Associe un nom à une adresse IPv6.
- **CNAME** : Redirige vers un autre domaine (un alias).
- **MX** : Indique les serveurs de messagerie.
- **TXT** : Contient des infos diverses (comme des données SPF pour les e-mails).
- **PTR** : Utilisé pour le reverse DNS.

---

## Comment ça fonctionne en pratique ?
1. L'appareil demande une adresse IP à un **serveur récursif**.
2. Le serveur récursif interroge :
   - Un **serveur racine**.
   - Un **serveur TLD**.
   - Un **serveur autoritaire**.
3. Il renvoie la réponse (comme une adresse IP) et la garde en mémoire pour être plus rapide la prochaine fois.

---

