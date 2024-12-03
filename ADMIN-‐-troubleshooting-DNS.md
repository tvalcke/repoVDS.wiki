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
Je ping google.com depuis le client (direction) et celui-ci fonctionne par contre un ping vers woodytoys.lab ne fonctionne pas.

![{71655642-1E91-4CC1-B991-0F10B58E8FD6}](https://github.com/user-attachments/assets/cf695004-3d38-48d5-b7b7-1caf15d0a0e9)

![{A4C45B34-FEFF-4BA0-8DAC-1A132C291B67}](https://github.com/user-attachments/assets/b22e7bf6-97e9-49b5-afc2-ee4fc6b7278b)

Un dig de woodytoys.lab et en direction du SOA ne fonctionnent pas non plus

![{24C55845-8043-47A5-B68C-FD642E98F2C6}](https://github.com/user-attachments/assets/ebb6698d-56c0-496a-a509-6d939e5ac416)

![{C9B2DFE1-5C5D-4765-A023-95A85A8E1824}](https://github.com/user-attachments/assets/f74ea746-c8e7-4e62-9cf5-042e122e65b8)


## Collecte des symptômes
J'ouvre wireshark en faisant un dig de woodytoys.lab. On voit que le résolveur connaît l'adresse du SOA mais celui-ci répond que le port n'est pas accessible.

![{67BE8EA0-1ADF-4F84-8467-621ADB167002}](https://github.com/user-attachments/assets/cb170080-2601-4662-923b-e4612ae75d21)


## description du problème
Le SOA est configuré pour uniquement écouter son adresse loopback (127.0.0.1) via l'instruction listen-on. Cela empèche les requêtes venant d'autres machine d'aboutir
![{84E4A135-9D46-4AD0-92BA-14634711835A}](https://github.com/user-attachments/assets/2ca411ce-3ef8-4a18-bb7e-ff98f5bd6cf1)



## Proposition de solution
J'ai ajouté l'adresse 192.168.0.0/24 dans le listen on du fichier de configuration du SOA, ce qui résoud le problème

![{1EB50D76-4386-490A-8F69-7ACF44430FD3}](https://github.com/user-attachments/assets/d6a77754-3e76-4f46-8f8b-2701ebe57a2f)


![{76B324F3-58F8-4651-9414-DEFE7709A684}](https://github.com/user-attachments/assets/7d5923a3-685f-4bce-b5f3-93ee65c8c465)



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

