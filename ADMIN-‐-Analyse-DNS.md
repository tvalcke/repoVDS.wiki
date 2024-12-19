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


![dnsWireshark](https://github.com/user-attachments/assets/c59d8314-eea3-460c-add3-26ccc4a7c7f5)

# Analyse des échanges DNS

## Description générale des échanges
La capture montre une résolution DNS classique. Le client (`192.168.0.11`) tente d’obtenir l’adresse IP pour le domaine `google.com`. Voici les étapes principales des échanges DNS :

1. **Requête initiale** : Une demande DNS est envoyée pour `A google.com` (adresse IPv4) et `AAAA google.com` (adresse IPv6).
2. **Récursion DNS** : Le serveur DNS effectue plusieurs requêtes pour obtenir la réponse finale en interrogeant :
   - Les **serveurs racines**.
   - Les **serveurs TLD** (gérant le domaine `.com`).
   - Les **serveurs autoritaires** responsables du domaine `google.com`.
3. **Réponse finale** : Le serveur retourne les adresses IP associées au domaine.

---

## Explication des champs d'en-tête DNS
Chaque paquet DNS inclut plusieurs champs importants dans son en-tête. Voici leur signification :

1. **ID (Identification)** : Un identifiant unique (par exemple, `0x1c18`) permet de faire correspondre une requête à sa réponse.
2. **Flags** :
   - `QR` : Indique si le message est une requête (0) ou une réponse (1).
   - `Opcode` : Type de requête (généralement `0` pour une requête standard).
   - `AA` : Bit d’autorité, activé si la réponse provient d’un serveur autoritaire.
   - `RD` : Requête récursive, activée pour demander au serveur de faire les recherches nécessaires.
   - `RA` : Récursion autorisée, indiquant si le serveur supporte les requêtes récursives.
3. **Questions** : Nombre de questions incluses dans la requête (souvent 1, comme `A google.com`).
4. **Answer RRs, Authority RRs, Additional RRs** : Comptent les enregistrements présents dans les sections correspondantes :
   - **Answer** : Contient les réponses directes (adresses IP, par exemple).
   - **Authority** : Répertorie les serveurs autoritaires responsables.
   - **Additional** : Fournit des informations supplémentaires, comme les adresses IP des serveurs autoritaires.

---

## Exploration des niveaux durant la récursion

1. **Serveur racine** :
   - La première requête demande les informations sur les serveurs du TLD `.com`.
   - Les serveurs racines (comme `l.root-servers.net`) répondent avec une liste de serveurs TLD responsables du domaine.
2. **Serveur TLD (`.com`)** :
   - Une nouvelle requête est envoyée au TLD pour localiser les serveurs autoritaires de `google.com`.
   - Les serveurs TLD (par exemple `g.gtld-servers.net`) renvoient les informations sur les serveurs NS autoritaires de Google.
3. **Serveur autoritaire (`google.com`)** :
   - Les serveurs NS de Google (par exemple `ns1.google.com`) fournissent les adresses IP associées à `google.com` (IPv4 et IPv6).

---

## Les Resource Records (RR) présents

Les enregistrements DNS présents dans les échanges incluent différents types :

1. **NS (Name Server)** : Indique les serveurs responsables d’un domaine :
   - Exemple : `ns1.google.com` pour le domaine `google.com`.
2. **A (Address)** : Associe un nom de domaine à une adresse IPv4.
   - Exemple : `google.com` → `74.125.71.139`.
3. **AAAA (IPv6 Address)** : Associe un nom de domaine à une adresse IPv6.
   - Exemple : `google.com` → `2a00:1450:400c:c02::8a`.
4. **OPT** : Utilisé pour EDNS (Extension Mechanisms for DNS), permettant des fonctionnalités avancées comme la gestion de paquets plus grands.

---

## Protocoles impliqués

- **DNS sur UDP (port 53)** :
  - Utilisé pour la majorité des requêtes DNS, car il est rapide et léger.
- **ARP (Address Resolution Protocol)** :
  - Visible au début de la capture, utilisé pour résoudre les adresses MAC nécessaires avant d’envoyer les paquets DNS.

---

## Résumé

Cette capture illustre une résolution DNS récursive typique où :
- Les serveurs racines, TLD et autoritaires sont interrogés en cascade.
- Les enregistrements `A` et `AAAA` permettent d’obtenir les adresses IP du domaine `google.com`.
- Les protocoles DNS sur UDP et ARP assurent la communication réseau.


# Différence entre Zone et Domaine dans le DNS

## **Domaine**
- Un domaine représente un espace logique dans la hiérarchie DNS.
- Il regroupe tous les noms associés à un domaine principal (par exemple, `example.com` inclut `www.example.com`, `mail.example.com`, etc.).
- Le domaine est un concept global qui inclut l'ensemble des sous-domaines et des enregistrements liés.

**Exemple :**
Le domaine `example.com` inclut :
- `www.example.com`
- `mail.example.com`
- `sub.example.com`

---

## **Zone**
- Une zone est une portion déléguée de l’espace de nom d’un domaine.
- Elle est gérée par un ou plusieurs serveurs DNS spécifiques qui sont autoritaires pour cette zone.
- Une zone peut inclure tout un domaine ou seulement une partie. Des sous-domaines spécifiques peuvent être délégués à d'autres zones.

**Exemple :**
- La zone `example.com` pourrait inclure `www.example.com` et `mail.example.com`.
- Une autre zone séparée pourrait être déléguée pour `sub.example.com`.


![20241219_154318](https://github.com/user-attachments/assets/503dba0e-4e15-48e4-b546-48421cdc818b)


> <small>fait avec l'aide de chatGPT </small>
