# Situation 1
## identification du problème
D'abord je ping google.com depuis la direction dans clients. Mais le message "Temporary failure in name resolution" apparait.
![{3522EED2-8EB4-4FF0-A01A-6A6015E84242}](https://github.com/user-attachments/assets/1593db74-2818-4517-9b38-8da13a3359d8)

## Collecte des symptômes
Je fais, à nouveau à partir du client, un dig sur google.com. le statut est refusé et le warning indique un problème lié à la récursion

![{6FFD297F-FB87-4699-8C73-7365544A9D2A}](https://github.com/user-attachments/assets/f6d0afbe-4468-47b9-9249-fbd5d5ea0fdc)

## description du problème
Je vais alors dans le fichier de configuration du résolveur et remarque que le réseau indiqué pour la récursion n'est pas le bon. Le réseau indiqué est le 192.168.1.0/24 alors qu'ici on à besoin du réseau 192.168.0.0/24, le résolveur ne gérait donc pas les demandes du réseau.

![{59C59255-F8F8-4953-8441-2963ABAAD89C}](https://github.com/user-attachments/assets/8dd4bd25-62fc-4674-b03c-90883e62ac54)

## Proposition de solution
Pour régler le problème je change le 192.168.0.1 existant par 192.168.0.0

![{0BB19C9D-1E03-4892-8814-4A5336F82C14}](https://github.com/user-attachments/assets/29fb4bf1-fcf3-4fb6-85e9-e8c48ea16007)

Grâce à cette simple modification, le ping fonctionne parfaitement et le dig ne présente plus d'erreurs

![{93D26FE5-F588-448B-86E9-66E56D706FFE}](https://github.com/user-attachments/assets/cf8c615e-b49d-4edb-b38c-8b93242f8049)
![{E608496A-C639-421B-B0C0-5740F588633B}](https://github.com/user-attachments/assets/f01621bb-b15d-41ec-af99-1cd8faebd1de)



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
Wireshark ne communique pas avec le SOA
![Ad41128_151126](https://github.com/user-attachments/assets/b60fbdc8-16e2-42e3-baa6-c140915813e9)

Le nom du domaine n'est pas trouvé lors de l'exécution d'un dig sur le résolvez mais sur le SOA le dig ne fait pas d'erreur
![Ac8_151006](https://github.com/user-attachments/assets/4fbfde64-c47f-45b9-a9ea-43b09b35d2fe)

## description du problème
Le résolver ne transfert pas au SOA les requêtes.
![Ae41128_151243](https://github.com/user-attachments/assets/649927d9-a1ed-426d-829a-30fdb374a1cf)

## Proposition de solution
Il faut ajouter la zone woodytoys.lab dans le fichier 

![Af0241128_151919](https://github.com/user-attachments/assets/fc72d809-9fb4-4734-bc62-51cb7223b896)

grâce à ça, le ping fonctionne 

![Ag28_152451](https://github.com/user-attachments/assets/85c9bb4e-edbe-46d8-9720-9c4626565043)

