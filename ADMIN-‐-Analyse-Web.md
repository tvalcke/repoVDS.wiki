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

# HTTP 2



Les traces présentées sont celles récoltées par Pierre-Alexandre, avec son accord préalable