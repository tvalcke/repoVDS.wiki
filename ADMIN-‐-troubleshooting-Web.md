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

Nous regardons alors ce que la commande netstat -nltpu renvoie sur dans la configuration du serveur web. Nous remarquons que le serveur apache écoute sur deux ports différents, le 8000 et le 80.

![Capture d'écran 2024-12-13 115945](https://github.com/user-attachments/assets/9f12d061-63c2-4812-a575-938c25f3f315)

Nous vérifions maintenant l'état du serveur grâce à la commande apache2ctl -S. On peut voir que le blog écoute sur le port 8000 et non pas sur le port 80.

![Capture d'écran 2024-12-13 120359](https://github.com/user-attachments/assets/48988cd8-4713-41b3-a48e-3f2483abc643)

## description du problème

Quand on teste la connexion sur le port 8000, le site blog est affiché. Ce qui veut dire que le serveur du site blog est configuré sur le port 8000.

![Capture d'écran 2024-12-13 120653](https://github.com/user-attachments/assets/8b56fcb7-2d93-4aa2-bf18-615e7488600e)

Le sous domaine blog n'est donc pas accessible via le bon port.

## Proposition de solution
Dans le fichier de configuration du blog dans le serveur web, il faut modifier le port d'écoute; le changer de 8000 à 80.

![Capture d'écran 2024-12-13 121048](https://github.com/user-attachments/assets/8893909b-210d-4791-81a3-213d24166c38)


![Capture d'écran 2024-12-13 121113](https://github.com/user-attachments/assets/541f6b7d-f3dd-4616-8688-0212a13f0027)

Maintenant ça fonctionne :

![Capture d'écran 2024-12-13 120653](https://github.com/user-attachments/assets/24283a0a-7af6-41b5-92cb-8d076893f22a)


Pour cet exercice, nous avons utilisé les outils suivants : links, wireshark, netstat -nltpu, apache2ctl -S




# Situation 2
## identification du problème

Lorsqu'on effectue un links de http://www.woodytoys.lab, nous sommes confrontés à une erreur 404. Pour pouvoir accéder au site, il faut taper un links de http://www.woodytoys.lab/index.html

![Capture d'écran 2024-12-13 123211](https://github.com/user-attachments/assets/e0f9b362-81eb-4252-b189-f957d5e064ed)

## Collecte des symptômes

Le site http://blog.woodytoys.lab/ est accessible, mais la page d'index ne s'affiche pas correctement lorsqu'on accède à l'adresse http://www.woodytoys.lab/

Nous faisons une capture wireshark pour voir ce qu'il se passe lors du link sans appeler index mais de nouveau, il n'y a rien d'anormal à signaler. Le problème doit venir de la configuration.

![Capture d'écran 2024-12-13 124620](https://github.com/user-attachments/assets/ca6c005e-91c6-496e-895c-2c511308eb67)

## description du problème
La page home.html n'existe pas donc on ne peut pas la trouver lors d'un links

![Capture d'écran 2024-12-13 125943](https://github.com/user-attachments/assets/44f11572-f2eb-4d7c-9694-20c17572781a)



## Proposition de solution
La page home.html n'existe pas mais index.html oui, il suffit donc je changer le DirtectoryIndex pour qu'il renvoie le bon fichier

![Capture d'écran 2024-12-13 125307](https://github.com/user-attachments/assets/6067db10-7e54-418c-a706-7bdc43fddf6b)

![Capture d'écran 2024-12-13 125340](https://github.com/user-attachments/assets/1519f9e2-5e32-4012-970d-9628bb85216d)


Maintenant tout refonctionne : 

![Capture d'écran 2024-12-13 115035](https://github.com/user-attachments/assets/653a235a-3853-4f1c-ba20-d3eec1ef7470)


Pour cet exercice, nous avons utilisé les outils suivants : links, wireshark