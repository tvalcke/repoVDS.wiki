Valcke Tristan & Préat Thomas
--
13 Décembre 2024 - 2TL1

# Situation 1
## identification du problème
Nous essayons dans un premier temps ( depuis le client) de links http://www.doodytoys.lab et le blog.woodytoys.lab. Le links du www fonctionne sans problème mais le blog redirige directement sur le www. Nous avons donc pour les deux links ce résultat : 

![Capture d'écran 2024-12-13 115035](https://github.com/user-attachments/assets/a55659cc-f6c7-4736-966f-ffeb54fdbf44)


## Collecte des symptômes
Nous lancons une capture Wireshark pour essayer de comprendre ce qu'il ne se passe pas comme prévu mais tout est normal dans cette trace, le DNS renvoie vers le bon serveur, l'erreur doit donc être dans celui-ci ( le serveur).

![Capture d'écran 2024-12-13 115834](https://github.com/user-attachments/assets/6e7d899b-3983-47d1-b2d6-9561c41aed3d)

Nous regardons alors ce que la commande netstat -nltpu renvoie sur dans la configuration du serveur web. Nous remarquons alors que le serveur apache écoute sur deux ports différents, le 8000 et le 80

![Capture d'écran 2024-12-13 115945](https://github.com/user-attachments/assets/9f12d061-63c2-4812-a575-938c25f3f315)

Nous vérifions maintenant l'état du serveur grâce à la commande apache2ctl -S. On peut voir que le blog écoute sur le port 8000 et non pas sur le port 80.

![Capture d'écran 2024-12-13 120359](https://github.com/user-attachments/assets/48988cd8-4713-41b3-a48e-3f2483abc643)

## description du problème

Quand on teste la connexion sur le port 8000, le site blog est affiché. Ce qui veut dire que le serveur du site blog est configuré sur le port 8000.

![Capture d'écran 2024-12-13 120653](https://github.com/user-attachments/assets/8b56fcb7-2d93-4aa2-bf18-615e7488600e)

Le sous domaine blog n'est donc pas accessible via le bon port

## Proposition de solution
Dans le fichier de configuration du blog dans le serveur web, il faut modifier le port d'écoute; le changer de 8000 à 80.

![Capture d'écran 2024-12-13 121048](https://github.com/user-attachments/assets/8893909b-210d-4791-81a3-213d24166c38)


![Capture d'écran 2024-12-13 121113](https://github.com/user-attachments/assets/541f6b7d-f3dd-4616-8688-0212a13f0027)

Maintenant ça fonctionne :

![Capture d'écran 2024-12-13 120653](https://github.com/user-attachments/assets/24283a0a-7af6-41b5-92cb-8d076893f22a)


Pour cet exercice, nous avons utilisé les outils suivants : links, wireshark, netstat -nltpu, apache2ctl -S

# Situation 2
## identification du problème

## Collecte des symptômes

## description du problème

## Proposition de solution

Pour cet exercice, nous avons utilisé les outils suivants :