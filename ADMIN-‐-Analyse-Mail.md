## Fonctionnement du mail

[mail.pdf](https://github.com/user-attachments/files/18187641/mail.pdf)

# Analyse des échanges SMTP avec Wireshark
![mail1](https://github.com/user-attachments/assets/25f1ad91-9ff9-4464-bfbe-9f158a396043)


## Ouverture de la connexion TCP

Avant de pouvoir commencer à échanger des messages SMTP, le client et le serveur doivent établir une connexion TCP:

SYN envoyé par le client pour initier la connexion.
SYN-ACK du serveur pour confirmer.
ACK final du client.
Ces étapes sont visibles dans les paquets (lignes 1 à 3)

## Lancement de la session SMTP

Avec la connexion en place, la session SMTP peut commencer :

Le serveur se présente avec un message d’accueil,``` 220 mail.woodytoys.lab``` (ligne 5), indiquant qu’il est prêt à dialoguer.
Le client répond avec un HELO, une commande utilisée pour se présenter (ligne 7).
Le serveur valide la prise de contact avec  ```250 OK```.

## Envoi de l’e-mail

Cette étape se découpe en 3 étapes :

Déclaration de l’expéditeur : Le client commence par envoyer une commande MAIL FROM, précisant l’adresse de l’expéditeur (ligne 9).
Indication du destinataire : Ensuite, avec RCPT TO, le client informe le serveur de l’adresse du destinataire (ligne 11).
Transmission du contenu : Le client utilise la commande DATA pour envoyer le texte de l’e-mail. Les données circulent entre les lignes 15 et 17.
Une fois que tout est envoyé, le serveur confirme la réception avec un message ```250 2.0.0 OK``` (ligne 23).

## Fin de la session SMTP

Quand l’e-mail est envoyé et validé, le client termine la session SMTP en envoyant un``` QUIT``` (lignes 26 à 29). Le serveur répond et met fin à la communication.

## Fermeture de la connexion TCP
Pour finir proprement, le serveur envoie un paquet avec le flag ```FIN```, qui est accusé réception par le client. Cette phase, visible entre les lignes 30 et 33, marque la fin de l’échange.

### En Résumé

Cette capture Wireshark montre toutes les étapes nécessaires pour envoyer un mail via SMTP. On passe par l’établissement de la connexion TCP, le lancement de la session, l’envoi du message, puis la fermeture propre de la communication


# Analyse d’une consultation d’e-mails via IMAP avec Wireshark

![mail2](https://github.com/user-attachments/assets/412b4f92-f89a-4a01-b43f-c0f852b062e0)

## Connexion TCP

Le client envoie un SYN pour initier la connexion.
Le serveur répond par un SYN-ACK.
Le client termine avec un ACK.
Ces échanges permettent de préparer la communication.

## Authentification et accès à la boîte de réception

Une fois la connexion en place, le client passe à l’authentification et à la sélection de la boîte de réception :

Il s’identifie avec une commande ```LOGIN```, en fournissant son nom d’utilisateur et son mot de passe (visible lignes 6 à 9).
Ensuite, il envoie ```SELECT INBOX``` pour indiquer qu’il souhaite accéder à sa boîte principale.

##  Consultation des e-mails

Une fois connecté à la boîte de réception, le client utilise ```FETCH``` pour récupérer les informations des e-mails.

Cette commande permet d’extraire les en-têtes (comme les sujets ou les noms des expéditeurs) etque les contenus des messages (généralement en texte/plain).
Le serveur répond en fournissant ces informations

## Maintien de la session active et déconnexion

Pour éviter une déconnexion automatique due à l’inactivité, le client envoie régulièrement des commandes ```NOOP```. Cela maintient la connexion vivante.

Quand l’utilisateur termine sa consultation, la session est clôturée avec une commande ```CLOSE```.


##  Fermeture de la connexion TCP

Enfin, la communication TCP est terminée par le serveur, qui envoie un paquet avec le drapeau ```FIN```, suivi d’une confirmation du client.


### En résumé 

Cette capture illustre les étapes nécessaires pour consulter des e-mails via IMAP : de l’établissement de la connexion TCP à la récupération des messages, en passant par l’authentification et la gestion de la session. Même si la capture n'est pas complète, elle donne un bon aperçu du processus en action.





> <span style="font-size: 2px;">Les traces récoltées sont celles de Pierre-Alexandre, avec son accord  -- </span>
> <small>fait avec l'aide de chatGPT </small>