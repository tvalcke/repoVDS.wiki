#! Mon ordi étant mort au meilleur moment, je n'ai plus les screenshots, j'ai donc rapidement refais le troubleshooting sur un ordi de l'échec et fait des photos avec mon téléphone. Malheureusement il manque quelques photos par manque de temps mais le principal y est.

# Situation 1
## identification du problème
Quand j'essaie de ping google.com depuis le client, une erreur s'affiche : "ping: google.com: Temporary failure in name resolution". L'erreur semble alors venir d'un problème de résolution de domaine
![20241128_142440](https://github.com/user-attachments/assets/4359f71f-aa3f-4884-9152-293641a5c490)
## Collecte des symptômes
Lorsqu'on fait un dig de google de nouveau à partir du client, un warning apparait indiquant que la recursion n'est pas disponible
## description du problème
On peut voir en allant dans le fichier named.conf que celui-ci est mal configuré, en effet, un mauvais réseau à été entré dans la partie allow-recursion.
![20241128_143616](https://github.com/user-attachments/assets/e9394029-f018-41a3-a463-56ca13a71e3b)

## Proposition de solution
Pour réparer ça il suffit de changer le mauvais réseau dans la partie allow-recursion du fichier named.conf. J'ai mis 192.168.0.0 à la place de 192.168.1.0 .
![20241128_143940](https://github.com/user-attachments/assets/a967672c-fc2f-40d0-959e-dc55e69afebe)

# Situation 2
## identification du problème
A nouveau, j'essaye de ping google.com depuis le client et cette fois ci cela fonctionne. J'essaye donc de ping www.woodytoys.lab ( toujours depuis le client) mais le serveur n'a visiblement pas pu résoudre le nom de domaine de woodytoys en IP
## Collecte des symptômes
En ouvrant wireshark, je constate que le résolveur répond au SOA mais n'établit pas de connection avec lui
Lorsque je fais un dig pour obtenir le serveur de www.woodytoys.lab, le nom de domaine n'est pas trouvé. Par contre, un dig pour le serveur SOA retourne un résultat.
![20241128_145233](https://github.com/user-attachments/assets/6c71d00a-3aa1-4bbe-b9d2-3519a76a3eca)

## description du problème
Le SOA n'a pas été correctement configuré, ce qui fait qu'il écoute sur une adresse incorrecte.
![20241128_145935](https://github.com/user-attachments/assets/fab00398-7528-4979-b2dd-b252e01f5e39)

## Proposition de solution
J'ai changé le listen-on 127.0.0.1 en any, avec cette modification ça fonctionne
![20241128_150200](https://github.com/user-attachments/assets/8b343d7c-d9d7-47aa-8be0-dfe1cbdfb582)


# Situation 3
## identification du problème
La commande ping www.google.com fonctionne mais pas ping www.woodytoys.lab, le message d'erreur est - Service not known.
![Aa_150749](https://github.com/user-attachments/assets/e82c89d2-bcf3-420f-88b7-c9c3e728901a)
![Ab8_150901](https://github.com/user-attachments/assets/75babbbc-e80f-4f44-86cd-4c59a7594345)

## Collecte des symptômes
## description du problème
## Proposition de solution