## version 2 - amélioration de ma compréhension et donc étoffer et réérire 

# DNS, DoH et DoT : Sécurisation de la résolution DNS en administration réseau

Le DNS (Domain Name System) , est un service essentiel qui permet aux ordinateurs et smartphones de traduire des noms de domaine comme www.ephec.be en adresses IP compréhensibles par les machines. C’est un peu le "bottin téléphonique" d’Internet. Pourtant, dans sa version d’origine (définie par les RFC 1034 et 1035), le DNS envoie toutes ses requêtes en clair sur le réseau, sans aucune forme de chiffrement. Cela signifie que n’importe qui, entre votre appareil et le serveur DNS, peut voir les sites que l'on cherche à atteindre, voire intercepter ou manipuler ces requêtes.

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
- **Limite** : DNSSEC ne chiffre pas les échanges, il ne protège donc pas la confidentialité des requêtes.

---

## 3. DoT (DNS over TLS)

- **Principe** : 

DNS over TLS (DoT) chiffre les requêtes DNS entre le client et le résolveur en utilisant le protocole TLS, la même technologie que celle qui sécurise le trafic HTTPS. DoT opère au niveau de la couche transport (couche 4 du modèle OSI), ce qui signifie que toutes les requêtes DNS du système d’exploitation (et donc de toutes les applications) peuvent être protégées par ce protocole, tant que le résolveur le supporte

- **Port utilisé** : 853/TCP exclusivement.

- **Avantages** : 
  - Chiffrement de bout en bout - Les requêtes et réponses DNS sont protégées contre l’interception, la modification et le spoofing par des attaquants ou des intermédiaires réseau
  - Protection globale : Comme DoT s’intègre au niveau du système, il chiffre les requêtes DNS de toutes les applications, pas seulement celles des navigateurs web

- **Inconvénients** :
  - Facile à bloquer : Un administrateur ou un censeur peut interdire tout le trafic DoT en bloquant le port 853, ce qui rend le protocole inefficace dans les environnements restrictifs ou soumis à la censure
  - Moins discret : Le trafic DoT est facilement identifiable comme du DNS, ce qui peut poser problème pour contourner la surveillance ou la censure
  - Compatibilité : Tous les résolveurs et équipements réseau ne supportent pas encore DoT nativement, ce qui peut nécessiter des mises à jour ou des solutions tierces

- **Cas d’usage** : idéal pour chiffrer tout le trafic DNS d’un réseau local (routeurs, firewalls, appliances de sécurité).

> DoT protège tout le trafic DNS au niveau système, facilite la gestion réseau, mais reste détectable et bloquable.

---

## 4. DoH (DNS over HTTPS)

- **Principe** : 
Encapsule les requêtes DNS dans le protocole HTTPS, en utilisant HTTP/2 ou HTTP/3 sur TLS. DoH fonctionne donc à la couche application (couche 7 du modèle OSI), ce qui permet d’intégrer la résolution DNS directement dans des applications comme les navigateurs web (Firefox, Chrome, Edge, etc.)
- **Port utilisé** : 443/TCP (le même que le trafic web sécurisé).

- **Avantages** :
  - Discrétion et contournement de la censure : En utilisant le port 443, DoH rend le trafic DNS pratiquement impossible à distinguer du trafic web classique, ce qui permet de contourner la plupart des dispositifs de censure ou de filtrage DNS
  - Confidentialité renforcée : Les FAI, administrateurs réseau ou attaquants ne peuvent pas facilement surveiller, bloquer ou manipuler les requêtes DNS 
chiffrées via DoH
  - Adoption rapide : DoH est supporté nativement par de nombreux navigateurs et applications, ce qui facilite son déploiement côté utilisateur

- **Inconvénients** :
  - Surveillance et gestion réseau compliquées : Pour les administrateurs, il devient très difficile de superviser, filtrer ou journaliser le trafic DNS, car il est noyé dans le flux HTTPS global
  - Surcharge et latence : DoH ajoute une couche supplémentaire (HTTP/2 ou HTTP/3), ce qui augmente la taille des paquets et la latence par rapport à DoT, même si cela reste faible dans la pratique

- **Cas d’usage** : Principalement utilisé dans les navigateurs (Firefox, Chrome, Edge), applications mobiles, ou pour les utilisateurs qui souhaitent une confidentialité maximale.

> DoH privilégie la confidentialité et la discrétion, s’intègre facilement dans les applications, mais complique la supervision réseau et peut introduire un léger surcoût en performance.

---

## 5. Comparatif technique DoT vs DoH

| Critère                | DoT (DNS over TLS)          | DoH (DNS over HTTPS)             |
|------------------------|----------------------------|----------------------------------|
| RFC                    | RFC 7858, RFC 8310         | RFC 8484                         |
| Port                   | 853/TCP                    | 443/TCP                          |
| Couche de transport    | TLS                        | HTTPS (HTTP/2/3 sur TLS)         |
| Facilité de blocage    | Facile (port dédié)        | Difficile (mélangé au HTTPS)     |
| Visibilité réseau      | Bonne                      | Faible                           |
| Déploiement            | OS, équipements réseau     | Navigateurs, applis, OS récents  |

---

## 6. Implémentation et configuration

### Sur Windows 10/11 et Windows Server 2022

- **DoH supporté nativement** à partir de Windows Server 2022 et Windows 10 build 19628+.
- **Activation via le registre** :  
  - Clé : `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters`
  - Valeur DWORD : `EnableAutoDoh` à 2.
- **Activation via stratégies de groupe** :
  - Chemin : `Configuration ordinateur > Stratégies > Modèles d’administration > Réseau > Client DNS`
  - Stratégie : **Configurer la résolution de noms DNS sur HTTPS (DoH)**.
- **PowerShell** :
  - Ajouter un serveur DoH :  
    ```bash
    Add-DnsClientDohServerAddress -ServerAddress '<adresse-IP>' -DohTemplate '<template-URL-DoH>'
    ```
  - Vérifier la liste des serveurs DoH :
    ```bash
    Get-DnsClientDohServerAddress
    ```
- **Serveurs publics compatibles** :
  - Cloudflare : 1.1.1.1, 1.0.0.1
  - Google DNS : 8.8.8.8, 8.8.4.4
  - Quad9 : 9.9.9.9, 149.112.112.112

---

## 7. Impacts en administration réseau

- **Sécurité** : DoT et DoH protègent contre l’interception et la modification des requêtes DNS (attaque MITM, spoofing).
- **Confidentialité** : Les requêtes DNS ne sont plus lisibles en clair, ce qui protège la vie privée des utilisateurs.
- **Surveillance & filtrage** :
  - DoT : permet encore la supervision du trafic DNS (port dédié).
  - DoH : rend la détection et le filtrage DNS très difficiles, car le trafic est masqué, mélangé dans le flux HTTPS global.
- **Problèmes potentiels** :
  - Perte de visibilité pour les administrateurs (DoH).
  - Risque de centralisation des requêtes DNS chez quelques grands opérateurs (Cloudflare, Google).
  - Compatibilité à vérifier avec certains services internes (ex : Active Directory ne supporte pas DoH côté serveur).

---

## 8. Bonnes pratiques

- **DNSSEC** : Activer DNSSEC sur les zones pour garantir l’intégrité des données DNS.
- **Choix du protocole** :  
  - Utiliser DoT sur les équipements réseau pour chiffrer tout le trafic DNS sortant.
  - Utiliser DoH pour les postes clients, notamment en mobilité ou pour contourner la censure.
- **Supervision** : Mettre en place des solutions de monitoring adaptées, et sensibiliser les utilisateurs aux enjeux de confidentialité et de sécurité.
- **Sélection du résolveur** : Privilégier des résolveurs publics fiables, respectueux de la vie privée, et compatibles DNSSEC.

---

## 9. Conclusion

La généralisation du chiffrement DNS avec DoT et DoH améliore significativement la confidentialité et la sécurité des utilisateurs. Toutefois, elle impose aux administrateurs réseau de repenser les outils de supervision et de filtrage, et de s’adapter à un contexte où le trafic DNS devient moins visible et plus difficile à contrôler. Le choix entre DoT et DoH dépendra du contexte d’utilisation, des politiques de sécurité et des besoins de l’organisation.

---

## Bibliographie

- RFC 1034, RFC 1035 – Domain Names – Concepts and Facilities / Implementation and Specification
- RFC 4033, RFC 4034, RFC 4035 – DNSSEC
- RFC 7858 – DNS over TLS
- RFC 8310 – Usage Profiles for DNS over TLS and DNS over DTLS
- RFC 8484 – DNS Queries over HTTPS (DoH)
- [Cloudflare – DNS sur TLS et DoH](https://www.cloudflare.com/fr-fr/learning/dns/dns-over-tls/)
- [Netwrix – DoH sur Windows 10](https://blog.netwrix.fr/2023/10/12/quest-ce-que-le-protocole-dns-sur-https-doh-et-comment-lactiver-sous-windows-10/)
- [Microsoft – Support DoH Windows Server 2022](https://learn.microsoft.com/fr-fr/windows-server/networking/dns/doh-client-support)
- [NeoConsultin – DNSSEC, DoH et DoT](https://neoconsultin.io/dnssec/)
- [IONOS – Le DNS over TLS](https://www.ionos.fr/digitalguide/serveur/securite/dns-over-tls/)
- [Numerama – DoH sur les navigateurs](https://www.numerama.com/tech/607934-firefox-quest-ce-que-le-dns-via-https-doh-active-par-defaut.html)

---

