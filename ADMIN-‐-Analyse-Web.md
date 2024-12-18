## Explication fonctionnement Web

[mail.pdf](https://github.com/user-attachments/files/18187264/mail.pdf)

# HTTP 1.1

![http11](https://github.com/user-attachments/assets/2dddf180-ae05-48b7-b0ca-1c19875f9de9)

## Demande client
Le client envoie une demande au serveur, dans la trace wireshark la requête est la suivante : ```GET /rfc-vf/rfc2616.html HTTP/1.1``` à la ligne 43. Le client demande ici d'envoyer le fichier rfc2616.html. Cette requête contient la méthode GET qui signifie "je veux récupérer cette ressource", le chemin vers la ressource (ici ```rfc-vf/rfc2616.html```), et la version d'HTTP utilisée.

## Réponse serveur
Une fois la reqête reçue, le serveur répond ( ligne 46 ) ```HTTP/1.1 200 OK``` (text/html). Ici, le serveur confirme que tout s'est bien passé avec le code ```200 OK```, et il précise que le type de contenu qu'il renvoie est du HTML (text/html). Cela permet au client de savoir quel type de données il va recevoir.

## En-têtes HTTP

Les en-têtes sont comme des étiquettes supplémentaires qui accompagnent les requêtes et les réponses. Elles fournissent des infos importantes comme l'hôte cible ou le type de contenu.

Dans la requête, l'en-tête Host dit au serveur où se trouve la ressource demandée : ```Host: rfc-vf/rfc2616.html.```

Dans la réponse, l'en-tête Content-Type indique que le contenu retourné est du HTML : ```Content-Type: text/html.```

Ces en-têtes permettent aux deux parties de savoir comment traiter les données.

## Corps de la Requête et de la Réponse

Le corps est la partie qui contient les données réelles envoyées. Dans une requête, il peut y avoir des informations comme des paramètres de formulaire, tandis que dans la réponse, c’est le contenu réel que le serveur envoie au client. Par exemple, dans la réponse du serveur, le corps contiendra du code HTML qui sera affiché dans le navigateur du client.
En résumé, le corps des échanges HTTP contient les données principales que les deux parties veulent partager.

# HTTP 2 vs HTTP 1.1

![http2](https://github.com/user-attachments/assets/2e0481af-90ae-45a0-b4b6-8a381c6ca305)

La trace ci-dessus montre un extrait de trafic réseau utilisant HTTP2, qui est la version améliorée du protocole HTTP classique

## Ce que change HTTP2

En utilisant HTTP2 au lieu de HTTP 1.1, on remarque plusieurs améliorations :

Les requêtes et réponses sont envoyées via des trames spécifiques à HTTP2 comme ```HEADERS``` et ```DATA```.
Contrairement à HTTP 1.1, HTTP2 envoie les données sous forme binaire, ce qui est plus efficace (par exemple, une image PNG est envoyée de manière optimisée).

## Les améliorations apportées par HTTP2

HTTP2 ne se contente pas de petites améliorations, c'est une refonte complète du protocole. Voici quelques nouvelles fonctionnalités qu'il introduit :

Avec HTTP2, plusieurs changements importants rendent la communication beaucoup plus rapide et efficace. Tout d’abord, HTTP2 utilise des trames spécifiques comme HEADERS et DATA, qui organisent mieux l'échange de données. Contrairement à HTTP 1.1, les informations sont envoyées sous forme binaire, ce qui permet de transmettre les données plus rapidement, comme par exemple une image PNG qui est optimisée pour le transfert.

## En pratique
HTTP2 apporte aussi des améliorations qui se ressentent immédiatement lors des échanges. Par exemple, grâce au multiplexage, plusieurs requêtes peuvent être envoyées en même temps, évitant ainsi les délais d'attente. Les en-têtes compressés réduisent la taille des données envoyées, ce qui accélère la transmission. En plus, la priorisation permet de traiter certaines requêtes en priorité, ce qui rend les échanges plus réactifs.

Tous ces changements rendent HTTP2 beaucoup plus rapide et efficace, en rendant les échanges de données plus fluides et plus rapides par rapport à HTTP 1.1.

## En résumé

Cette capture de trafic montre bien la différence entre HTTP 1.1 et HTTP2. Tandis qu'HTTP2 améliore la manière dont les données sont envoyées, ces changements se traduisent concrètement par une communication réseau plus rapide et plus fluide. C’est un grand pas en avant pour rendre le web encore plus réactif.





Les traces présentées sont celles récoltées par Pierre-Alexandre, avec son accord préalable